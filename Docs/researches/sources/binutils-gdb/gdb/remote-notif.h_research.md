# Research: sources/binutils-gdb/gdb/remote-notif.h

Source group: `group-000347-4819a69ef564`
Grouped report: `Docs/researches/groups/group-000347-4819a69ef564_research.md`

## `sources/binutils-gdb/gdb/remote-notif.h`

Purpose: defines the type system and state container for async remote notifications.

Important symbols/configuration:
- `struct notif_event`: polymorphic base type for notification payloads.
- `notif_event_up`: `std::unique_ptr<notif_event>`.
- `enum REMOTE_NOTIF_ID`: stable indexes for notification client slots; currently `REMOTE_NOTIF_STOP` and `REMOTE_NOTIF_LAST`.
- `struct notif_client`: callback vtable describing one notification type:
  - `name`
  - `ack_command`
  - `parse`
  - `ack`
  - `can_get_pending_events`
  - `alloc_event`
  - `id`
- `struct remote_notif_state`: per-remote mutable state with `notif_queue`, async token, and `pending_event[]`.

Dependencies and integration:
- Uses `<list>` and `<memory>`.
- Relies on `DISABLE_COPY_AND_ASSIGN`, async event handler type, and `remote_target` definitions from broader GDB headers.
- Exposes `notif_client_stop` and `notif_debug` for cross-module use.

Risks / study notes:
- `pending_event` is indexed by `REMOTE_NOTIF_ID`, so enum order and `notifs[]` order must stay aligned; `remote-notif.c` enforces this with a `static_assert`.
- This interface assumes at most one pending event per client type, matching the stub-side acknowledgment contract.
