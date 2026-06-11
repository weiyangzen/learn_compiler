# Research: sources/bpf-next/drivers/md/dm-vdo/action-manager.c

Source group: `group-002083-15edfacdf5e2`
Grouped report: `Docs/researches/groups/group-002083-15edfacdf5e2_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/action-manager.c`
Purpose: generic asynchronous action scheduler for VDO multi-zone components. It serializes operations per context, runs optional preamble and conclusion callbacks on an initiator thread, and applies a zone action across all zones one at a time via completions.

Important symbols/configuration:
- `struct action` stores one scheduled operation: admin-state code, preamble, per-zone function, conclusion, optional context, optional parent completion, and pointer to the alternate slot.
- `struct action_manager` owns one reusable `vdo_completion`, an `admin_state`, exactly two action slots, zone count, thread-routing callbacks, initiator thread ID, and context.
- `vdo_make_action_manager()` initializes the two-slot ring, admin state, and completion type `VDO_ACTION_COMPLETION`.
- Scheduling policy is intentionally small-buffered: only current action plus at most one pending action. If both slots are in use, callers get `VDO_COMPONENT_BUSY`.
- `launch_current_action()` starts the admin-state operation, sets up completion routing either directly to conclusion or through per-zone callbacks, then invokes the preamble.
- `apply_to_zone()` increments `acting_zone`, schedules either the next zone or the final conclusion requeue, then calls the zone action on the zone thread.
- `finish_action_callback()` clears the finished slot, advances to the next slot, runs the conclusion, finishes the admin-state operation, notifies the parent completion, and optionally launches the next pending/default action.
- Default fillers: `no_default_action`, `no_preamble`, `no_conclusion`.

Dependencies:
- VDO infrastructure: `admin-state`, `completion`, `status-codes`, `memory-alloc`, `types`, `vdo`.
- Thread affinity and completion helpers such as `vdo_prepare_completion_for_requeue`, `vdo_run_completion`, `vdo_continue_completion`.

Integration role:
- Provides reusable orchestration for zone-spanning admin operations elsewhere in VDO.
- Couples scheduling with `admin_state`, so an action is also an administrative state transition.

Risks:
- Only two slots exist; bursts of admin requests beyond one pending operation are rejected rather than queued.
- Lifetime is delicate: `finish_action_callback()` copies the current `struct action` by value before running conclusion/parent completion because either may free the manager.
- Error propagation uses `preserve_error()` and completion parent result forwarding; incorrect completion reuse elsewhere would be easy to break.

Study notes:
- The completion requeue flow is the main thing to understand: preamble on initiator thread, zone callbacks hopping across zone threads, then conclusion back on initiator thread.
- `vdo_schedule_default_action()` only runs while manager state is exactly normal operation.
