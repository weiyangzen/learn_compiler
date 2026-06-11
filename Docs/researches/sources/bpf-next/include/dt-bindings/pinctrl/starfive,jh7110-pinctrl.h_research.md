# Research: sources/bpf-next/include/dt-bindings/pinctrl/starfive,jh7110-pinctrl.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/starfive,jh7110-pinctrl.h`
Purpose: JH7110 pinctrl constants for SYS/AON pad numbering and simple GPIO default values. Important symbols: `PAD_GPIO*`, SD/GMAC/QSPI pad IDs, AON pad IDs, plus `GPOUT_*`, `GPOEN_*`, and `GPI_NONE`. Dependencies: none. Integration: DTS references these pad numbers in StarFive JH7110 pinctrl nodes. Risks/study: SYS and AON sections each start numbering from zero, so the consumer must know which controller namespace it is using.
