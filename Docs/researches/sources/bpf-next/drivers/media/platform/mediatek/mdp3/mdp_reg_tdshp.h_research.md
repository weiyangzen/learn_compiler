# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_tdshp.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_tdshp.h`
- Purpose: TDSHP register map for sharpening/histogram-related control.
- Important symbols: histogram config, TDSHP control/cfg/input/output geometry, histogram init addresses.
- Dependencies: TDSHP component ops and platform config flags.
- Integration role: optional sharpening/post-processing stage.
- Risks: histogram region size depends on platform-config fields such as `tdshp_hist_num`.
- Study notes: the component code explicitly zeroes histogram RAM during init.
