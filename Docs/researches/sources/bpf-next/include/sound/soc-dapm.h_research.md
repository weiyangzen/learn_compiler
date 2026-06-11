# Research: sources/bpf-next/include/sound/soc-dapm.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/soc-dapm.h`
- Purpose: Dynamic Audio Power Management object model, declaration macros, and control/routing APIs.
- Important symbols/config: huge macro family for declaring widgets (`SND_SOC_DAPM_*`), path-domain mixers/muxes/supplies, stream widgets, event widgets, and DAPM kcontrols; core structs are `snd_soc_dapm_route`, `snd_soc_dapm_path`, `snd_soc_dapm_widget`, `snd_soc_dapm_widget_list`, and `snd_soc_dapm_context`; enums cover bias levels, widget types, directions, and event flags.
- Dependencies/integration/risk: underpins graph-based power sequencing across cards, components, DAIs, and controls. Risks are graph correctness and event ordering: widget names, edge directions, event flags, and supply semantics all affect whether paths power up/down correctly, and failures can be subtle rather than compile-time visible.
