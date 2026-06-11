# Research: sources/babeltrace/src/ctf-writer/event.h

Source group: `group-000020-7767fb5f6c87`
Grouped report: `Docs/researches/groups/group-000020-7767fb5f6c87_research.md`

## `sources/babeltrace/src/ctf-writer/event.h`
Purpose: declares the shared event/event-class concrete structs plus common initialization/finalization and borrow helpers.

Important symbols/configuration:
- `struct bt_ctf_event_common` holds class pointer, wrapped header field, stream-event-context field, context field, payload field, and `frozen`.
- `bt_ctf_event_common_validate` / `bt_ctf_event_common_set_is_frozen` compile to real checks only under `BT_DEV_MODE`; otherwise they become cheap no-ops/macros.
- `BT_CTF_ASSERT_PRE_EVENT_COMMON_HOT` is the precondition used by mutable event setters.
- `bt_ctf_event_common_finalize()` releases all field refs and conditionally drops the class ref when the event has no parent.

Dependencies/integration:
- Sits between generic object/refcount infrastructure and concrete writer event/event-class implementations.
- Pulls in serialization (`ctfser`), validation, field wrappers, and stream/event public types.

Risks:
- Dev-mode-only validation means some invariants are debug-only and not enforced in production builds.
- Self-include of `"event.h"` is harmless because of include guards, but it is noisy and suggests header hygiene issues.

Study notes:
- Header wrapper indirection for event headers is special-case lifecycle handling, unlike plain context/payload fields.
- The finalizer comment is useful for understanding when class references are owned explicitly versus via parent hierarchy.
