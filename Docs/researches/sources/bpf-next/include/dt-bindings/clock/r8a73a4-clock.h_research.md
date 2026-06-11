# Research: sources/bpf-next/include/dt-bindings/clock/r8a73a4-clock.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/r8a73a4-clock.h`
Purpose: older Renesas binding mixing CPG clock IDs with MSTP bank bit numbers for R8A73A4. Key symbols: core PLL/divider clocks and selected MSTP1-5 module bits. Dependencies: none. Integration: DT consumers refer to these IDs while clock driver interprets bank grouping from comments. Risks/study: sparse module coverage indicates this is not a complete SoC-wide enumeration.
