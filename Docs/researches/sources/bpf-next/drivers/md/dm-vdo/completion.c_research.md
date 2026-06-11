# Research: sources/bpf-next/drivers/md/dm-vdo/completion.c

Source group: `group-002084-7b022fff2d35`
Grouped report: `Docs/researches/groups/group-002084-7b022fff2d35_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/completion.c`
- Purpose: implements the generic VDO completion engine for cross-thread asynchronous state machines.
- Important symbols/configuration: `vdo_initialize_completion`, `vdo_set_completion_result`, `vdo_launch_completion_with_priority`, `vdo_finish_completion`, `vdo_enqueue_completion`, and `vdo_requeue_completion_if_needed`.
- Dependencies visible here: `vdo` thread configuration and queueing, `vio`/completion typing, `status-codes`, and assertion/logging helpers.
- Integration role: this is the execution substrate for the rest of the code shown. `block-map` and `data-vio` both build long callback chains on top of these primitives, relying on callback-thread IDs and optional `requeue` to avoid stack growth.
- Risks: completion fields are intentionally thread-local except when handed off via queueing; calling code must not inspect or mutate them from arbitrary threads. `vdo_set_completion_result` preserves the first error, so later failures may be masked by design.
- Study notes: the key mental model is “prepare -> launch/requeue -> run callback or error handler -> possibly finish”. The `requeue` flag is not just scheduling polish; it is used to prevent deep same-thread callback recursion.
