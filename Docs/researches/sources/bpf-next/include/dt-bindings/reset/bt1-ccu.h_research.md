# Research: sources/bpf-next/include/dt-bindings/reset/bt1-ccu.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/bt1-ccu.h`
Purpose: Baikal-T1 CCU reset IDs for AXI and SYS domains. Important symbols: `CCU_AXI_*` and `CCU_SYS_*` namespaces. Dependencies: none. Integration: DTS uses these IDs with separate reset providers or controller blocks inside the CCU. Risks/study: the two namespaces both start at zero, so provider context matters.
