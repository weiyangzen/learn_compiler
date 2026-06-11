# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-regs.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-regs.c`
- Purpose: format negotiation, crop/scale validation, color-profile mapping, and translation from V4L2/VB2 buffer state into MDP/VPU image descriptors.
- Important symbols: `mdp_try_fmt_mplane()` clamps dimensions/planes/stride/sizeimage against per-format/per-platform limits; `mdp_try_crop()` enforces aligned crop/compose rectangles; `mdp_set_src_config()`/`mdp_set_dst_config()` populate `img_input`/`img_output`; `mdp_frameparam_init()` builds a default pipeline state.
- Dependencies/integration: consumes `mtk_mdp_driver_data->format` and `def_limit`, color-code helpers from `mtk-mdp3-regs.h`, and DMA-contig addresses from VB2; this is the main normalization layer between userspace V4L2 state and firmware-facing `img_*` structs.
- Risks/study notes: `mdp_clamp_align()` contains `min = 0 ? 0 : ...`, which is effectively dead-code syntax and worth re-reading carefully; scaling checks use integer division, so edge cases near ratio thresholds may round down; contiguous-plane address synthesis assumes tightly packed trailing planes.
