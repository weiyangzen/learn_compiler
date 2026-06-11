# Research: sources/bpf-next/include/dt-bindings/clock/rk3188-cru.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rk3188-cru.h`
Purpose: RK3188-specific overlay on the RK3188 common header. Key symbols: additional/reset-delta `SRST_*` definitions for extra cores, timers, HSIC, GPS, GPU bridge, and PTM/CTI blocks. Dependencies: includes `rk3188-cru-common.h`. Integration: final RK3188 binding is the common file plus these variant-specific reset indices. Risks/study: only reset deltas are added here.
