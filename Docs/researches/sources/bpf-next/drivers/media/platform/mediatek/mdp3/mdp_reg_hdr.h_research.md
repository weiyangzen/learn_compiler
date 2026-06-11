# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_hdr.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_hdr.h`
- Purpose: HDR block register definitions.
- Important symbols: top/relay/size/histogram/tile-position registers and masks.
- Dependencies: component config code.
- Integration role: lets command-queue programming control HDR enable, relay, histogram, and subframe geometry.
- Risks: histogram address/control fields are mask-heavy and easy to misuse without external docs.
- Study notes: HDR subframe programming mixes geometry and histogram enable/address state.
