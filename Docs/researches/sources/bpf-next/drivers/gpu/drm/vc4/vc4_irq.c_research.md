# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_irq.c

Source group: `group-001820-2809dd4a72dd`
Grouped report: `Docs/researches/groups/group-001820-2809dd4a72dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_irq.c`
- Purpose: interrupt management for the V3D engine on VC4 generation 4: handles binning/render completion and binner overflow memory.
- Important symbols/configuration:
  - `V3D_DRIVER_IRQS` selects the three interrupts this driver owns: `OUTOMEM`, `FLDONE`, `FRDONE`.
  - Workqueue recovery for overflow memory is in `vc4_overflow_mem_work()`.
  - Completion handlers split binning and render phases: `vc4_irq_finish_bin_job()` and `vc4_irq_finish_render_job()`.
  - Install/reset lifecycle: `vc4_irq_prepare()`, `vc4_irq_enable()`, `vc4_irq_disable()`, `vc4_irq_install()`, `vc4_irq_uninstall()`, `vc4_irq_reset()`.
- Dependencies:
  - V3D register macros from `vc4_regs.h`, VC4 job queue/perfmon/fence helpers from `vc4_drv.h`, tracepoints from `vc4_trace.h`.
  - Linux IRQ/workqueue primitives and DRM device logging.
- Integration role:
  - Connects hardware completion interrupts to the VC4 job scheduler. It advances jobs between bin/render queues, signals fences, wakes waiters, and keeps the GPU fed.
- Risks:
  - Explicitly guarded to VC4 Gen4 only; higher gens should not use this path.
  - Correctness depends on `job_lock`, `bin_bo_lock`, and queue ordering. Overflow handling also depends on deferred work re-enabling `OUTOMEM` only after memory is provisioned.
- Study notes:
  - The render path is the most important: it updates `finished_seqno`, moves jobs to `job_done_list`, handles perfmon lifetime, and signals fences.
