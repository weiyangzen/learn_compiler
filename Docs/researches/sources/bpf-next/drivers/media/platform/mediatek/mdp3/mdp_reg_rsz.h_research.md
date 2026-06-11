# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_rsz.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_rsz.h`
- Purpose: RSZ register definitions for scaler programming.
- Important symbols: enable/control/input-output size/coeff-step/subpixel offset registers and `RSZ_ETC_CONTROL`.
- Dependencies: resize component ops.
- Integration role: core scaling block in many MDP pipelines.
- Risks: many control masks are dense and undocumented here.
- Study notes: the visible driver programs separate luma/chroma offsets and can toggle extra ETC control on newer SoCs.
