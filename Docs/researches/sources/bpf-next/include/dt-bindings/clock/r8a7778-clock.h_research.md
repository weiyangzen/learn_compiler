# Research: sources/bpf-next/include/dt-bindings/clock/r8a7778-clock.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/r8a7778-clock.h`
Purpose: legacy Renesas binding for R8A7778 with CPG plus MSTP bank bits. Key symbols: core `PLLA/PLLB/B/OUT/P/S/S1` and module bits across MSTP0/1/3/5. Dependencies: none. Integration: driver must interpret bank-local stop bits using the comment groupings. Risks/study: header exports only selected modules, not an exhaustive table.
