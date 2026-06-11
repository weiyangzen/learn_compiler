# Research: sources/binutils-gdb/gdb/remote-notif.c

Source group: `group-000347-4819a69ef564`
Grouped report: `Docs/researches/groups/group-000347-4819a69ef564_research.md`

## `sources/binutils-gdb/gdb/remote-notif.c`

Purpose: implements async remote notification handling for the GDB remote protocol. It parses notification packets, tracks unacknowledged events, queues them, and schedules safe follow-up processing.

Important symbols/configuration:
- `notif_debug`: runtime debug flag exposed through `set/show debug notification`.
- `notifs[]`: static registry of supported notification clients; currently only `notif_client_stop`.
- `remote_notif_ack` and `remote_notif_parse`: shared helpers around client-specific parse/ack callbacks.
- `handle_notification`: main packet classifier and queueing logic.
- `remote_notif_process`: drains queued notification types and asks each client to fetch pending events if allowed.
- `remote_async_get_pending_events_handler`: event-loop callback used in non-stop mode.

Dependencies and integration role:
- Depends on `notif_client` implementations defined elsewhere, especially `notif_client_stop`.
- Uses async event loop primitives (`create_async_event_handler`, `mark_async_event_handler`, `clear_async_event_handler`).
- Integrates with target execution mode: non-stop mode defers notification processing via async token; all-stop mode intentionally postpones processing until protocol sequencing is safe.
- `remote_notif_state_allocate` creates per-remote notification state and registers the event source.

Risks / edge cases:
- Correctness depends on strict sequencing with the stub: only one unacknowledged event per notification type is tracked in `pending_event[]`.
- Unknown notifications are ignored for forward compatibility; this prevents breakage but may hide unsupported new features.
- The comment around all-stop vs non-stop is critical: sending `vNotif` at the wrong time can violate the expected stop-reply sequence.

Study notes:
- This file is mostly orchestration, not payload semantics. The interesting abstraction is `notif_client`: parse, ack, pending-event eligibility, and event allocation are all delegated.
- `handle_notification` stores parsed events only after successful parse, avoiding partial pending state on exceptions.
