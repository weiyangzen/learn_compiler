# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_trace.h

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_trace.h`
- Purpose: Tracepoint definitions for DPU display, encoder, plane, IRQ, CTL, RM, VBIF, and debug counter activity.
- Important symbols: many `TRACE_EVENT`/`DEFINE_EVENT` blocks; helper macros `DPU_ATRACE_BEGIN/END/FUNC` and `DPU_ATRACE_INT`; RM-specific events include `trace_dpu_rm_reserve_ctls()` and `trace_dpu_rm_reserve_lms()`.
- Dependencies/integration: Includes DRM rectangle helpers plus DPU CRTC/encoder/plane/HW headers so tracepoint payloads can reference driver structs and enums; included by implementation files to emit `trace_*` calls.
- Risks: `dpu_enc_phys_vid_irq_enable` and `dpu_enc_phys_vid_irq_disable` print `__entry->drm_id` where `refcnt` is expected, so trace output is wrong for that field; `dpu_trace_counter` ignores the `pid` argument and records `current->tgid`.
- Study notes: Good source for understanding what the driver considers key lifecycle events. RM, CTL pending flush, PP/INTF TE, and command-mode completion traces are especially useful for correlating atomic commits with hardware behavior.
