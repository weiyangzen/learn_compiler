# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_trace.h

Source group: `group-001769-6a0319748bbb`
Grouped report: `Docs/researches/groups/group-001769-6a0319748bbb_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_trace.h`
- Purpose: defines Panthor tracepoints for GPU power-state visibility and job IRQ latency/contents.
- Important symbols:
  - `TRACE_EVENT_FN(gpu_power_status, ...)` records shader/tiler/L2 power bitmaps and hooks custom register/unregister callbacks from `panthor_hw.h`.
  - `TRACE_EVENT(gpu_job_irq, ...)` records firmware job IRQ event mask and handler duration in ns.
- Dependencies/configuration:
  - Standard Linux tracepoint infrastructure; includes `panthor_hw.h` for callback symbols.
- Integration role:
  - Observability only; useful for debugging power sequencing and delayed firmware IRQ processing.
- Risks/study notes:
  - `gpu_job_irq` measures only interrupt-handler enqueue latency, not full downstream workqueue processing, which the comment explicitly notes.
