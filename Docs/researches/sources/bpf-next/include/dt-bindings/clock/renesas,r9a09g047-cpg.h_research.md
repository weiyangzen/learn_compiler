# Research: sources/bpf-next/include/dt-bindings/clock/renesas,r9a09g047-cpg.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/renesas,r9a09g047-cpg.h`
Purpose: minimal R9A09G047 core-clock list. Key symbols: a short set for system, CA55 cores/peripheral clock, CM33, CST, IOTOP, SPI, GBETH, USB2/USB3 references. Dependencies: `renesas-cpg-mssr.h`. Integration: much narrower than the older RZ/R-Car headers, likely exposing only public top-level clocks. Risks/study: no module clocks or resets are defined here.
