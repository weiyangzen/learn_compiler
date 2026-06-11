# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_writeback.h

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_writeback.h`
- Purpose: Writeback connector wrapper type and init prototype.
- Important symbols: `struct dpu_wb_connector` extends `drm_writeback_connector` with `wb_enc` and `maxlinewidth`; `to_dpu_wb_conn()` container helper; `dpu_writeback_init()`.
- Dependencies/integration: Couples DRM writeback objects to DPU encoder code via `dpu_encoder_phys.h`.
- Risks: State is intentionally minimal; width limits are cached here, so any runtime catalog change would not propagate.
- Study notes: Useful mostly as the ownership bridge between DRM WB core and DPU encoder helpers.
