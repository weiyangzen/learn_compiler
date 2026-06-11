# Research: sources/bpf-next/include/dt-bindings/clock/rk3368-cru.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rk3368-cru.h`
Purpose: RK3368 CRU binding. Key symbols: dual big/little PLL/ARM clocks, broad peripheral/media clock gates, and a long reset map covering cluster, memory, video, PHY, and peripheral logic. Dependencies: none. Integration: expresses both heterogenous CPU-cluster and multimedia clocking in one flat ID space. Risks/study: reset namespace shows duplicated subsystem patterns for big/little clusters and display/video blocks, so cluster affiliation is the key reading aid.
