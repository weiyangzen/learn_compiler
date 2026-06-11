# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_writeback.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_writeback.c`
- Purpose: DRM writeback connector implementation for DPU.
- Important symbols: `dpu_wb_conn_get_modes()` synthesizes no-EDID modes capped by `catalog->caps->max_mixer_width`; `dpu_wb_conn_atomic_check()` validates writeback FB size, `maxlinewidth`, and `DRM_FORMAT_MOD_LINEAR`; job hooks call `dpu_encoder_prepare_wb_job()` / `dpu_encoder_cleanup_wb_job()`.
- Dependencies/integration: Uses DRM writeback connector helpers, `dpu_kms` catalog limits, and encoder-side writeback job helpers.
- Risks: mode enumeration is intentionally conservative because bandwidth/source-split support is incomplete; only linear modifiers are accepted, so compressed/tiled WB paths are unsupported here.
- Study notes: The connector is lightweight: the encoder owns most real writeback work, while this file enforces mode/job constraints and connector registration.
