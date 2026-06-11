# Research: sources/bpf-next/include/dt-bindings/clock/rk3128-cru.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rk3128-cru.h`
Purpose: RK3128 CRU clock and reset binding. Key symbols: PLL/core clocks, many `SCLK/DCLK/ACLK/PCLK/HCLK` IDs, and a large reset index set. Dependencies: none. Integration: complete SoC-wide ABI for CRU-managed resources. Risks/study: the same conceptual clock can appear as source, gate, drv, and sample variants; naming precision matters.
