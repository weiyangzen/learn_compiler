# Research: sources/bpf-next/include/dt-bindings/clock/r8a7779-clock.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/r8a7779-clock.h`
Purpose: legacy R8A7779 CPG/MSTP binding. Key symbols: core PLL and divider clocks, MSTP0/1/3 module bits for serial, USB, DU, VIN, SDHI, MMC. Dependencies: none. Integration: DTS binds to banked stop-bit numbers through this header. Risks/study: module numbers are raw bit positions; the “MSTP n” comments are semantically required.
