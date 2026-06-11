# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_pad.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_pad.h`
- Purpose: PAD register map and masks.
- Important symbols: `MDP_PAD_CON`, picture size, width/height size registers.
- Dependencies: component config code.
- Integration role: padding block programming for newer pipelines.
- Risks: extremely minimal abstraction; meaning of width/height size vs pic size is external.
- Study notes: visible code resets width/height then writes `PIC_SIZE` per subframe.
