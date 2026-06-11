# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_lm.c

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_lm.c`
- Purpose: layer-mixer hardware driver for output sizing, border color, blend-stage programming, alpha routing, MISR capture, and per-generation init of LM ops.
- Important symbols: `_stage_offset()` maps `enum dpu_stage` to catalog-defined register windows; `dpu_hw_lm_setup_out()` programs `LM_OUT_SIZE` and split-left/right via `BIT(31)` in `LM_OP_MODE`; three blend setup paths exist for pre-v4, v4+, and v12+ (`setup_blend_config*`), mainly differing in alpha packing and register layout.
- v12+ specifics: border color uses 10-bit channel masks and moved registers; alpha-out changes from global `LM_OP_MODE` programming to per-stage `LM_BLEND0_OP BIT(30)` in `dpu_hw_lm_setup_color3_v12()`; blendstage source routing is explicit through `LM_BG_SRC_SEL_V12` and `LM_BLEND0_FG_SRC_SEL_V12`.
- Dependencies: relies on catalog data (`dpu_lm_cfg`, `dpu_lm_sub_blks`, `features`), register helpers from `dpu_hw_util.h`, common MISR helpers in `dpu_hw_util.c`, and enums/constants from `dpu_hw_mdss.h`.
- Integration role: `dpu_hw_lm_init()` is the version switchboard used by higher display code to bind the correct function table for each mixer instance; LM objects are later consumed by KMS/CRTC composition paths.
- Risks/study notes: `_set_staged_sspp()` only recognizes DMA0-5 and VIG0-3 as valid routed inputs, so RGB/CURSOR sources are not handled here; invalid stage or pipe mappings fail with `-EINVAL`; v12 blendstage reset semantics depend on magic reset value `0x0000c0c0`, worth tracing against hardware docs.
