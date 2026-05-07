<!--
SPDX-FileCopyrightText: 2026 shellkeep contributors
SPDX-License-Identifier: GPL-3.0-or-later
-->

# State File Format

This document describes the JSON formats used by shellkeep for persistence.

## Shared State

**Server path**: `~/.shellkeep/shared.json`

**Local cache path**: `$XDG_DATA_HOME/shellkeep/cache/servers/<fingerprint>/shared.json`

Stores workspace and tab metadata shared by all devices connected to the same
server. Updated atomically (write to temp, rename).

```json
{
  "schema_version": 4,
  "version_uuid": "f7a6c6b0-79a0-44a2-84cb-1bc5d76a5e1a",
  "last_modified_by": "work-laptop",
  "last_modified": "2026-03-26T10:00:00Z",
  "workspaces": {
    "work": {
      "name": "work",
      "uuid": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
      "tabs": [
        {
          "session_uuid": "tab-0",
          "tmux_session_name": "shellkeep-0",
          "title": "user@server.com",
          "position": 0,
          "server_window_id": "main",
          "updated_at": "2026-03-26T10:00:00Z"
        }
      ],
      "updated_at": "2026-03-26T10:00:00Z"
    }
  },
  "hidden_windows": [
    {
      "server_window_id": "hidden-1",
      "name": "Scratch",
      "workspace": "work",
      "tabs": [
        {
          "session_uuid": "tab-hidden",
          "tmux_session_name": "shellkeep-hidden",
          "label": "Scratch"
        }
      ]
    }
  ]
}
```

### Fields

| Field | Type | Description |
|-------|------|-------------|
| `schema_version` | u32 | Current version is 4. Used for migrations. |
| `version_uuid` | string | Changes on every write for conflict detection. |
| `last_modified_by` | string | Client ID of the device that last wrote shared state. |
| `last_modified` | string | RFC 3339 timestamp. |
| `workspaces` | object | Map of workspace name → workspace object. |
| `workspaces.*.name` | string | Workspace display name. |
| `workspaces.*.uuid` | string | Unique workspace identifier. |
| `workspaces.*.tabs` | array | Ordered list of tab states in this workspace. |
| `workspaces.*.tabs[].session_uuid` | string | Unique tab identifier. |
| `workspaces.*.tabs[].tmux_session_name` | string | Remote tmux session name. |
| `workspaces.*.tabs[].title` | string | Display title of the tab. |
| `workspaces.*.tabs[].position` | usize | Position in the tab bar (0-indexed). |
| `workspaces.*.tabs[].server_window_id` | string? | Server-side window identifier containing this tab. |
| `workspaces.*.tabs[].updated_at` | string | Last metadata update timestamp. |
| `workspaces.*.updated_at` | string | Last workspace metadata update timestamp. |
| `hidden_windows` | array | Hidden window snapshots shared across devices. |
| `hidden_windows[].server_window_id` | string | Server-side ID for the hidden window. |
| `hidden_windows[].name` | string | Hidden window display name. |
| `hidden_windows[].workspace` | string? | Workspace that owns the hidden window. |
| `hidden_windows[].tabs` | array | Tabs preserved in the hidden window. |
| `hidden_windows[].tabs[].session_uuid` | string | Hidden tab session UUID. |
| `hidden_windows[].tabs[].tmux_session_name` | string | Hidden tab tmux session name. |
| `hidden_windows[].tabs[].label` | string | Hidden tab display label. |

## Per-Device State

**Server path**: `~/.shellkeep/clients/<client-id>.json`

**Local cache path**: `$XDG_DATA_HOME/shellkeep/cache/servers/<fingerprint>/<client-id>.json`

Stores state that is specific to one device, such as window geometry and the
last active workspace.

```json
{
  "schema_version": 4,
  "last_modified": "2026-03-26T10:00:00Z",
  "client_id": "work-laptop",
  "window_geometry": {
    "main": {
      "x": 100,
      "y": 200,
      "width": 1024,
      "height": 768
    }
  },
  "hidden_sessions": ["tab-hidden"],
  "last_active_window": "main",
  "last_workspace": "work"
}
```

### Fields

| Field | Type | Description |
|-------|------|-------------|
| `schema_version` | u32 | Current version is 4. Used for migrations. |
| `last_modified` | string | RFC 3339 timestamp. |
| `client_id` | string | Unique client identifier from config or auto-generated value. |
| `window_geometry` | object | Map of server window ID → persisted position and size. |
| `window_geometry.*.x` | i32? | Window X coordinate, if known. |
| `window_geometry.*.y` | i32? | Window Y coordinate, if known. |
| `window_geometry.*.width` | u32 | Window width in pixels. |
| `window_geometry.*.height` | u32 | Window height in pixels. |
| `hidden_sessions` | string[] | Hidden session UUIDs for this device. |
| `last_active_window` | string? | Last focused server window ID. |
| `last_workspace` | string? | Last active workspace for this device. |

## Legacy State

Schema v1 and v2 used a single per-client state file. Schema v3 still kept
`last_workspace` and `window_geometry` on the shared object. Schema v4 split
that data into shared and per-device files.

The loader accepts legacy `environments` and `last_environment` keys as aliases
for migration only. New files should write `workspaces` and `last_workspace`.

## Recent Connections

**Path**: `~/.local/share/shellkeep/recent.json`

Stores the last 50 SSH connections.

```json
{
  "connections": [
    {
      "label": "user@server.com",
      "ssh_args": ["user@server.com", "-p", "2222"],
      "host": "server.com",
      "user": "user",
      "port": "2222",
      "alias": null,
      "last_connected": 1711667200,
      "host_key_fingerprint": null
    }
  ]
}
```

### Fields

| Field | Type | Description |
|-------|------|-------------|
| `label` | string | Display label (usually "user@host"). |
| `ssh_args` | string[] | CLI arguments passed to ssh. |
| `host` | string | Hostname or IP. |
| `user` | string | SSH username. |
| `port` | string | SSH port. |
| `alias` | string? | Optional friendly name. |
| `last_connected` | u64? | Unix timestamp of last connection. |
| `host_key_fingerprint` | string? | SHA256 host key fingerprint. |

## Configuration

**Path**: `~/.config/shellkeep/config.toml`

See [config.rs](../src/config.rs) for all sections and defaults.

## Crash Dumps

**Path**: `~/.local/state/shellkeep/crashes/crash-<timestamp>-<pid>.txt`

Plain text file with backtrace. Never contains terminal content or credentials.

## Log File

**Path**: `~/.local/state/shellkeep/logs/shellkeep.log`

Append-only log with tracing output. No ANSI colors.
