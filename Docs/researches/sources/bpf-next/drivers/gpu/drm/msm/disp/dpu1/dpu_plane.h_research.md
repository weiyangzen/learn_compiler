# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_plane.h

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_plane.h`
- Purpose: plane-specific state extension and exported plane helpers.
- Important symbols: `struct dpu_plane_state` extends DRM plane state with `pipe[]`, `pipe_cfg[]`, assigned `stage`, QoS-remap flag, pending flag, computed bandwidth/clock, dirtyfb requirement, and resolved memory layout; declarations for flush, error injection, plane init, danger signal control, and plane resource assignment.
- Dependencies: DRM CRTC types plus KMS/MDSS/SSPP headers.
- Integration role: shared contract between KMS/CRTC resource management and the DRM plane implementation.
- Risks/study notes: `PIPES_PER_PLANE` sizing bakes in the current multirect/stage topology; pending-state tracking is software-only and must stay aligned with commit/flush ordering.
