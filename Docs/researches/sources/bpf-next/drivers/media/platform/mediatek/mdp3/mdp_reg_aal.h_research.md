# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_aal.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_aal.h`
- Purpose: AAL register offset and mask definitions for MDP3.
- Important symbols: `MDP_AAL_EN`, `MDP_AAL_CFG`, size/output registers, and matching `*_MASK` constants.
- Dependencies: consumed by component programming code.
- Integration role: isolates AAL MMIO layout from command-queue logic.
- Risks: masks are raw literals; no field breakdown is provided here.
- Study notes: `CFG_MAIN` exists separately from `CFG`, which matches the two-stage programming seen in `mtk-mdp3-comp.c`.
