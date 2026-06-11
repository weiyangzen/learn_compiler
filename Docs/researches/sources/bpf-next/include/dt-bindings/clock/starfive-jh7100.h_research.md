# Research: sources/bpf-next/include/dt-bindings/clock/starfive-jh7100.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/starfive-jh7100.h`
Purpose: main JH7100 top-level clock ID ABI. Important symbols: root/source clocks, CPU/bus/DDR/media/USB/VIN/VOUT/peripheral clocks, three explicit PLL outputs, and `JH7100_CLK_END` for sizing. Dependencies/integration: central contract between JH7100 clock driver and all DT consumers. Risks/study: this flat list mixes root, muxed, divided, and gate-like outputs; names carry the structural meaning because numbering alone does not.
