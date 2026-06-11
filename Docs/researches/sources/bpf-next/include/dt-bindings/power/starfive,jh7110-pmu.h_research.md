# Research: sources/bpf-next/include/dt-bindings/power/starfive,jh7110-pmu.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/starfive,jh7110-pmu.h`
Purpose: StarFive JH7110 PMU domain IDs. Important symbols: main domains `SYSTOP`, `CPU`, `GPUA`, `VDEC`, `VOUT`, `ISP`, `VENC`, and AON domains `DPHY_TX/RX`. Dependencies: none. Integration: DTS references these IDs against main and AON PMU providers. Risks/study: main and AON domain spaces are separate and both start at zero.
