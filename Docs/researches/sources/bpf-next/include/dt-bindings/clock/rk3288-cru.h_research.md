# Research: sources/bpf-next/include/dt-bindings/clock/rk3288-cru.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rk3288-cru.h`
Purpose: RK3288 CRU binding. Key symbols: five PLLs, extensive `SCLK/ACLK/PCLK/HCLK`, dual DDR controller references, and a very large reset namespace. Dependencies: none. Integration: full ABI for a feature-rich multimedia SoC. Risks/study: this file contains many parallel PHY/controller/reset groups; numbering density makes accidental reuse easy.
