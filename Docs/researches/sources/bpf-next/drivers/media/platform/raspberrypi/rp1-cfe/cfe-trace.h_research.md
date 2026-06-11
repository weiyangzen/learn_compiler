# Research: sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/cfe-trace.h

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/cfe-trace.h`
- Purpose: tracepoint definitions for buffer lifecycle, job scheduling, frame timing, and CSI2/FE IRQ state.
- Important symbols: `TRACE_EVENT(cfe_buffer_queue)`, `cfe_buffer_complete`, `cfe_frame_start/end`, `cfe_prepare_next_job`, `csi2_irq`, `fe_irq`, plus the `DECLARE_EVENT_CLASS` reuse for buffer events.
- Dependencies: kernel tracepoint infrastructure and vb2 buffer structs.
- Integration role: enabled by `#define CREATE_TRACE_POINTS` in `cfe.c`; gives the driver observability without changing hot-path logic.
- Risks/study notes: `TRACE_INCLUDE_FILE` hardcodes a relative path, so file relocation would require matching trace include maintenance. CSI2 status flag macros are duplicated here from `csi2.c`, which is convenient for tracing but another place to keep synchronized.
