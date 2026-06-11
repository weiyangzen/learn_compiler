# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_gp.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_gp.c`
Purpose: geometry processor (GP) IP handling and GP scheduler pipe backend. Key symbols: IRQ handling in `lima_gp_irq_handler()`, async soft reset helpers, task validation/run/recover/error hooks, hard reset/poll helpers, version print, and GP task slab/pipe init. Dependencies: DRM userspace frame ABI (`drm_lima_gp_frame`), VM helpers for heap VA matching, scheduler pipe API, and GP register definitions. Integration role: validates and runs GP command streams, handles recoverable out-of-memory on heap BOs by extending the heap, and wires GP into the scheduler. Risks/study notes: task recovery only works when the failing heap BO matches `PLBU_ALLOC_START_ADDR`; soft-reset state is carried between jobs via `ip->data.async_reset`. IRQ handler distinguishes recoverable heap exhaustion from fatal errors.
