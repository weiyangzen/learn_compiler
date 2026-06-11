# Research: sources/bpf-next/include/dt-bindings/clock/r7s72100-clock.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/r7s72100-clock.h`
Purpose: older Renesas-style clock binding for R7S72100 using base clocks plus MSTP bank bit positions. Key symbols: `R7S72100_CLK_*` core clocks and grouped `MSTP2` through `MSTP13` module bits. Dependencies: none. Integration: consumers need both the macro and its MSTP bank context from comments. Risks/study: module values repeat across banks, so the bank comment is part of the ABI meaning.
