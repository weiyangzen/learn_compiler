# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_ovl.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_ovl.h`
- Purpose: OVL register map and masks.
- Important symbols: enable, ROI, datapath/source control, layer 0 config, and layer 0 source size.
- Dependencies: component config code.
- Integration role: used for simple relay-style overlay path configuration.
- Risks: relay vs active composition semantics are encoded in magic bits in callers.
- Study notes: only layer 0 is touched in visible code.
