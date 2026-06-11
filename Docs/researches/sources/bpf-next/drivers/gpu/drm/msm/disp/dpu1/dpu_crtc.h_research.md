# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_crtc.h

Source group: `group-001713-882c719091fa`
Grouped report: `Docs/researches/groups/group-001713-882c719091fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_crtc.h`
Purpose: declarations for DPU CRTC objects, state containers, frame events, CRC source enums, and public helper APIs.

Important symbols/configuration: `enum dpu_crtc_client_type`, SMMU transition enums, `enum dpu_crtc_crc_source`; `struct dpu_crtc` holds runtime event state, frame-pending tracking, perf state, and SMMU status; `struct dpu_crtc_state` extends atomic state with bandwidth flags, LM bounds, perf request, mixer assignments, and CRC bookkeeping.

Dependencies: includes `dpu_kms.h` and `dpu_core_perf.h`, plus DRM/kthread types.

Integration role: shared state contract used by `dpu_crtc.c`, perf code, encoder callbacks, and resource-management code.

Risks: `dpu_crtc_get_client_type()` currently returns `RT_CLIENT` for any CRTC with a state pointer and only `NRT_CLIENT` for null-state cases, which is likely too coarse for the documented RT/NRT distinction; `DPU_CRTC_FRAME_EVENT_SIZE` is 4 while a separate `DPU_CRTC_MAX_EVENT_COUNT` macro says 16 and is unused here, suggesting stale or mismatched assumptions.

Study notes: this header reveals the intended model: CRTC owns virtual composition/runtime state, while hardware-resource specifics live in mixer arrays filled during atomic check.
