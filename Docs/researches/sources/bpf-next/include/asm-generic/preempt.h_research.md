# Research: sources/bpf-next/include/asm-generic/preempt.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/preempt.h`
- Purpose: generic preemption-count access/manipulation and scheduling hooks.
- Key symbols/config: `preempt_count()`, `preempt_count_ptr()`, `init_task_preempt_count`, `should_resched()`, `__preempt_count_add/sub`, `__preempt_count_dec_and_test`, and `__preempt_schedule*` selection under `CONFIG_PREEMPTION`/dynamic preemption configs.
- Dependencies/integration: depends on `thread_info`, `tif_need_resched()`, and scheduler entry points.
- Risks/study notes: `set_preempt_need_resched`/`clear_*` are empty here, so this generic model relies on separate thread-flag state rather than embedding a resched bit into the preempt counter.
