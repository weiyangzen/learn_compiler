# Research: sources/bpf-next/include/dt-bindings/clock/rk3188-cru-common.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rk3188-cru-common.h`
Purpose: shared Rockchip RK3188-family common clock/reset IDs. Key symbols: PLL/core clocks, gate IDs across all clock classes, and a broad reset table. Dependencies: none. Integration: base namespace reused by `rk3066a-cru.h` and `rk3188-cru.h`. Risks/study: subtype headers layer extra reset indices on top, so this should be read as a common baseline, not a full SoC description by itself.
