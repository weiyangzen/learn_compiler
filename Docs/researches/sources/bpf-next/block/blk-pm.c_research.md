# Research: sources/bpf-next/block/blk-pm.c

Source group: `group-000964-99ec457a0750`
Grouped report: `Docs/researches/groups/group-000964-99ec457a0750_research.md`

## `sources/bpf-next/block/blk-pm.c`
- Purpose: request-queue runtime power-management coordination for block devices using request-based I/O.
- Important symbols/configuration: `blk_pm_runtime_init()`, `blk_pre_runtime_suspend()`, `blk_post_runtime_suspend()`, `blk_pre_runtime_resume()`, `blk_post_runtime_resume()`.
- Dependencies: uses queue freeze/unfreeze from blk-mq, PM-only queue gating, `percpu_ref` mode switching, and Linux runtime PM APIs (`pm_runtime_*`, `pm_request_autosuspend()`).
- Integration role: bridges runtime PM state transitions with queue admission control so suspend only happens when no non-PM requests are active, and resume re-enables request flow.
- Risks: suspend path relies on precise sequencing: set `pm_only`, freeze queue, switch `q_usage_counter` to atomic, then test zero. Breaking the ordering would allow races with `blk_queue_enter()` or suspend with in-flight I/O.
- Study notes: this file is small but important for how PM interacts with blk-mq freezing. The comments explain why `percpu_ref_tryget`/atomic switching is used instead of normal queue entry.
