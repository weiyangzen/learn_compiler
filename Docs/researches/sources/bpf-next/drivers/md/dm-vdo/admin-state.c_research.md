# Research: sources/bpf-next/drivers/md/dm-vdo/admin-state.c

Source group: `group-002083-15edfacdf5e2`
Grouped report: `Docs/researches/groups/group-002083-15edfacdf5e2_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/admin-state.c`
Purpose: implementation of the VDO administrative state machine and helpers for starting/finishing operations, drains, loads, and resume flows with completion notification.

Important symbols/configuration:
- Declares many singleton `admin_state_code` objects and exports them as pointers, e.g. `VDO_ADMIN_STATE_NORMAL_OPERATION`, `...OPERATING`, `...SUSPENDING`, `...SUSPENDED`, `...RESUMING`, etc.
- Each state code carries boolean traits: `normal`, `draining`, `loading`, `quiescing`, `quiescent`, `operating`.
- `get_next_state()` encodes legal transitions from current state + requested operation to the completion state, returning `NULL` when invalid.
- `begin_operation()` is the core state transition gate: validates requested transition, ensures no existing waiter, installs waiter and `next_state`, marks current state as the operation, optionally runs an initiator callback, and handles immediate-completion cases.
- `vdo_finish_operation()` completes the current operation, moves to `next_state` after the initiator phase, and notifies the waiter.
- Higher-level wrappers specialize behavior:
  - drain: `vdo_start_draining()`, `vdo_finish_draining*()`
  - load: `vdo_start_loading()`, `vdo_finish_loading*()`
  - resume: `vdo_start_resuming()`, `vdo_finish_resuming*()`
  - generic op: `vdo_start_operation*()`
- `check_code()` centralizes type checks and error completion notification.

Dependencies:
- Uses VDO logging, completion, error/status codes, allocation helpers, and basic types.
- Public structure definitions live in `admin-state.h`.

Integration role:
- Provides the state-transition backbone used by the action manager and presumably broader VDO lifecycle code.
- Encodes policy about which operations are legal from which administrative states.

Risks:
- State encoding is pointer-identity based for many transitions (`operation == VDO_ADMIN_STATE_SAVING`, etc.), so singleton identity must remain stable.
- `begin_operation()` rejects new operations when `state->waiter` is non-NULL; waiter lifecycle bugs would stall future admin work.
- Some invalid-state paths both log and complete the waiter, so callers should avoid double-reporting.

Study notes:
- `get_next_state()` is the most important function for reasoning about legal transitions.
- The `starting`/`complete` flags handle the case where an initiator callback synchronously completes its own operation before `begin_operation()` fully unwinds.
