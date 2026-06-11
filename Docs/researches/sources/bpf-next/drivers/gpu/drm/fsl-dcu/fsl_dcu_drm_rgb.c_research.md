# Research: sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_rgb.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_rgb.c`
Purpose: output plumbing for simple RGB/LVDS style use, exposing one encoder plus either panel-backed connector or bridge attach. Important symbols: `fsl_dcu_drm_encoder_create()`, connector funcs/helpers, `fsl_dcu_attach_panel()`, `fsl_dcu_create_outputs()` with legacy `fsl,panel` fallback and modern OF graph/panel-or-bridge discovery. Dependencies/integration: uses DRM panel/bridge/of helpers and optional TCON bypass. Risks/study notes: encoder is always initialized as `DRM_MODE_ENCODER_LVDS`; mode validation hard-rejects widths not divisible by 16, matching DCU hardware packing constraint.
