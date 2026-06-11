# Research: sources/bpf-next/include/dt-bindings/clock/rk3036-cru.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rk3036-cru.h`
Purpose: Rockchip RK3036 CRU binding for clocks and soft resets. Key symbols: generic PLL/core IDs, `SCLK/ACLK/PCLK/HCLK` gate IDs, and `SRST_*` indices. Dependencies: none. Integration: DT and CRU driver share these raw indices. Risks/study: generic macro names like `PLL_APLL` collide across Rockchip headers, so only one SoC header should be included at a time.
