# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder.h

Source group: `group-001713-882c719091fa`
Grouped report: `Docs/researches/groups/group-001713-882c719091fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder.h`
Purpose: public declarations for encoder-facing events, display-info input, and the virtual encoder API used by CRTC and other DPU subsystems.

Important symbols/configuration: frame event bits (`DONE`, `ERROR`, `PANEL_DEAD`, `IDLE`), `IDLE_TIMEOUT`, `MAX_H_TILES_PER_DISPLAY`, `struct msm_display_info`, and exported functions for CRTC assignment, vblank toggling, kickoff lifecycle, timing queries, waits, topology updates, CRC support, writeback job prep/cleanup, and commit validation.

Dependencies: depends on DRM CRTC types and `dpu_hw_mdss.h` enums.

Integration role: narrow interface between encoder internals and the rest of the DPU driver; CRTC code mainly uses these functions without needing `struct dpu_encoder_virt`.

Risks: header exposes timing/clone/topology features without documenting callback context or locking expectations; `IDLE_TIMEOUT` is a macro expression whose exact value is easy to overlook.

Study notes: when reading callers, map them back to the bigger subsystems in `dpu_encoder.c`: topology negotiation, kickoff, synchronization, and event routing.
