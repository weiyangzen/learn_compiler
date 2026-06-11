# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_ccorr.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_ccorr.h`
- Purpose: CCORR register map and masks.
- Important symbols: `MDP_CCORR_EN`, `MDP_CCORR_CFG`, `MDP_CCORR_SIZE`.
- Dependencies: component config code.
- Integration role: used for relay-mode enable and size programming.
- Risks: minimal map; behavior relies on caller knowing which bits matter.
- Study notes: size mask is symmetric 13-bit width/height packing.
