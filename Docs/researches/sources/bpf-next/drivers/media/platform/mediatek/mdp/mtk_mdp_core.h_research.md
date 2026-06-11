# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_core.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_core.h`
- Purpose: core data model for the legacy MDP driver.
- Important symbols: format/frame/context/device structs, variant scaling/alignment limits, flags like `MTK_MDP_VPU_INIT` and `MTK_MDP_CTX_ERROR`, and debug macros gated by `DEBUG`.
- Dependencies: V4L2/vb2 APIs plus `mtk_mdp_vpu.h` and `mtk_mdp_comp.h`.
- Integration role: common type layer shared across m2m, VPU, register-population, and core files.
- Risks: `mtk_mdp_pix_limit` is referenced through pointers here but its concrete definition lives in `mtk_mdp_m2m.c`, so consumers rely on forward visibility elsewhere.
- Study notes: the driver keeps image metadata in `mtk_mdp_frame` and mirrors V4L2 colorspace fields in the context.
