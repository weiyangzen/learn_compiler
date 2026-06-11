# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_regs.c

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_regs.c`
- Purpose: fills legacy VPU shared-memory structures from current V4L2 frame/context state.
- Important symbols: `mtk_mdp_map_color_format()` converts V4L2 fourcc to firmware-facing MDP color enums; `mtk_mdp_hw_set_*` functions populate `ctx->vpu.vsi`.
- Dependencies: shared-memory structs from `mtk_mdp_ipi.h` via core/VPU headers.
- Integration role: bridge between Linux/V4L2 state and firmware ABI, not direct MMIO programming.
- Risks: unknown formats only log and return `MDP_COLOR_UNKNOWN`; stride fields are deliberately zeroed because “MDP will calculate it by color format,” so firmware assumptions are critical.
- Study notes: despite filename `regs`, this file is about VPU message content, not register writes.
