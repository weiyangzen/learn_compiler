# Research: sources/bpf-next/include/dt-bindings/clock/rk3228-cru.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rk3228-cru.h`
Purpose: RK3228 CRU binding. Key symbols: PLL/core IDs, many peripheral/media clock gates, and a large reset map covering USB, video, crypto, and display subsystems. Dependencies: none. Integration: used directly by DT clock/reset consumers on RK3228. Risks/study: media blocks are split into pre/core/noC clocks, so review should track hierarchy rather than names alone.
