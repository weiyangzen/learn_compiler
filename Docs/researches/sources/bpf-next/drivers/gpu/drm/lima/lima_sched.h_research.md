# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_sched.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_sched.h`
Purpose: public scheduler-side data model for Lima tasks, contexts, pipes, and saved error tasks. Key symbols are `struct lima_sched_task`, `struct lima_sched_pipe`, the fixed maxima (`LIMA_SCHED_PIPE_MAX_*`), and the pipe callback table embedded as function pointers (`task_run`, `task_fini`, `task_error`, `task_recover`, `task_mask_irq`). Integration/risk: this header is the contract between generic scheduling code and per-pipe hardware code; consumers must fill the callback set consistently, and `lima_sched_pipe_mmu_error()` shows the intended error path entry point.
