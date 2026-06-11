# Research: sources/bpf-next/include/dt-bindings/power/marvell,mmp2.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/marvell,mmp2.h`
Purpose: Marvell MMP2/MMP3 power-domain IDs. Important symbols: `MMP2_POWER_DOMAIN_GPU`, `AUDIO`, `MMP3_POWER_DOMAIN_CAMERA`, and `MMP2_NR_POWER_DOMAINS`. Dependencies: none. Integration: DTS uses these indices with the Marvell power-domain provider. Risks/study: mixed `MMP2`/`MMP3` naming in one header is intentional and the count macro fixes ABI cardinality.
