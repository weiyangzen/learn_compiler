# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_pp.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_pp.c`
Purpose: pixel processor backend and PP scheduler pipe implementation, including Mali-450 broadcast mode. Key symbols: per-PP and bcast IRQ handlers, async/hard reset helpers, frame register writer, PP/bcast init hooks, task validate/run/fini/error/MMU-error/mask-irq functions, and PP task slab/pipe init. Dependencies: userspace frame ABIs for Mali-400 and Mali-450, DLBU and broadcast helpers, VM/scheduler infrastructure, and PP registers. Integration role: runs PP jobs across one or more PP cores, optionally using DLBU+broadcast on Mali-450, and reports completion when all participating cores finish. Risks/study notes: broadcast IRQ handling scans processors and infers completion by status/interrupt state, so races here are subtle. Soft-reset wait semantics differ for individual PP vs bcast mode. Error path hard-resets every PP and resets bcast state if present.
