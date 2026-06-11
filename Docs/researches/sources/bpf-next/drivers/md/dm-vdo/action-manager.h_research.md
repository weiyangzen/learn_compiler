# Research: sources/bpf-next/drivers/md/dm-vdo/action-manager.h

Source group: `group-002083-15edfacdf5e2`
Grouped report: `Docs/researches/groups/group-002083-15edfacdf5e2_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/action-manager.h`
Purpose: public interface and callback type definitions for the VDO action manager.

Important symbols/configuration:
- Defines callback signatures:
  - `vdo_zone_action_fn`
  - `vdo_action_preamble_fn`
  - `vdo_action_conclusion_fn`
  - `vdo_action_scheduler_fn`
  - `vdo_zone_thread_getter_fn`
- Declares opaque `struct action_manager`.
- Exposes constructors, current-operation/context getters, default-action scheduling, and the three scheduling entry points:
  - `vdo_schedule_action()`
  - `vdo_schedule_operation()`
  - `vdo_schedule_operation_with_context()`

Dependencies:
- Includes `admin-state.h` and `types.h`, so callers see admin-state codes and thread/zone types.

Integration role:
- Defines the abstraction boundary for multi-zone admin orchestration in VDO.
- Documents the sequencing contract and the “single active + one pending” scheduling model in comments.

Risks:
- API documentation says at least one of preamble/action/conclusion must be non-NULL, but that contract is enforced by caller discipline rather than visible checks in the implementation.
- Since action submission must come from a single initiator thread, misuse by callers can violate assertions.

Study notes:
- Read this header first for the mental model, then `action-manager.c` for slot management and completion choreography.
