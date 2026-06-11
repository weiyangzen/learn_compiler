# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_crtc.c

Source group: `group-001713-882c719091fa`
Grouped report: `Docs/researches/groups/group-001713-882c719091fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_crtc.c`
Purpose: main virtual CRTC implementation for the DPU driver, covering atomic check/begin/flush/enable/disable, mixer/blend programming, color management, CRC capture, frame-event handling, resource assignment, and debugfs.

Important symbols/configuration: `_dpu_crtc_blend_setup*` builds stage/mixer programming from plane state; `_dpu_crtc_check_and_setup_lm_bounds` splits output across mixers with max-width enforcement; `_dpu_crtc_setup_cp_blocks` programs PCC/gamma through DSPP ops; `dpu_crtc_atomic_check` allocates RM resources, assigns planes, updates dirtyfb requirements, and invokes perf checks; `dpu_crtc_commit_kickoff` coordinates encoder kickoffs and frame-pending accounting; CRC support spans `dpu_crtc_parse_crc_source`, MISR setup, and vblank-time collection; frame events are processed asynchronously through `kthread_work`.

Dependencies: heavy coupling to DRM atomic helpers, DPU RM/global state, encoder APIs, plane state, VBIF error clearing, perf subsystem, DSPP/LM/CTL hardware ops, and runtime PM.

Integration role: central orchestration point between user-visible DRM state and low-level DPU hardware programming. It bridges plane composition, resource reservation, perf voting, encoder scheduling, vblank/CRC reporting, and teardown.

Risks: `dpu_crtc_get_client_type()` from the header makes all valid CRTCs look RT, which affects perf aggregation and NRT handling; `atomic_inc(&bandwidth_ref)` in `atomic_check` has no visible rollback on failure in this file; `_dpu_crtc_check_and_setup_lm_bounds` naïvely splits width equally and may not handle odd-pixel or more complex ROI cases beyond what unseen code tolerates; `_dpu_crtc_setup_cp_blocks` allocates gamma LUT memory during atomic begin; frame event pool is only 4 entries, so heavy event bursts can overflow and ratelimit-log.

Study notes: read this with the catalog files open. Many behaviors are data-driven: mixer counts, DSPP presence, 3D merge, and CWB capability all come from the selected `dpu_mdss_cfg`.
