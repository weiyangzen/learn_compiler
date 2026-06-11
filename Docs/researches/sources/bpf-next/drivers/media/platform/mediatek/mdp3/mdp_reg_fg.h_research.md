# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_fg.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_fg.h`
- Purpose: FG block register map.
- Important symbols: `MDP_FG_TRIGGER`, `MDP_FG_FG_CTRL_0`, `MDP_FG_FG_CK_EN`, tile info registers.
- Dependencies: component config code.
- Integration role: supports reset/trigger and per-subframe tile programming.
- Risks: no field semantics beyond masks.
- Study notes: the visible component code uses FG only on MT8195-style layouts.
