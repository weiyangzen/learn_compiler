# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_merge.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_merge.h`
- Purpose: MERGE block register definitions.
- Important symbols: enable and several config registers `CFG_0/4/12/24/25`.
- Dependencies: component and resize merge-path logic.
- Integration role: auxiliary block for RSZ2/RSZ3 pipelines on newer SoCs.
- Risks: all masks are `0xFFFFFFFF`, so callers must know exact bit encoding elsewhere.
- Study notes: merge is configured as a companion to certain resizer paths, not as a standalone processing element here.
