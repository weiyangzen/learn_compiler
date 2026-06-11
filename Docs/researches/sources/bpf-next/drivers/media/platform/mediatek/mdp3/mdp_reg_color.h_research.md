# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_color.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_color.h`
- Purpose: COLOR block register offsets and masks.
- Important symbols: start/interrupt/output-select/internal-size registers and CM enable bits.
- Dependencies: component config code.
- Integration role: supports initialization, per-frame start programming, and per-subframe size updates.
- Risks: many masks are broad and opaque.
- Study notes: the driver uses this block mostly in a relay/configuration role, not for rich color-matrix programming.
