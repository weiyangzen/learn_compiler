# Research: sources/bpf-next/include/dt-bindings/reset/sun5i-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun5i-ccu.h`
Purpose: Very small Allwinner sun5i reset header for USB PHY, GPS, display engine, TVE, CSI, VE, GPU, and IEP. Important symbols are simple leaf reset IDs without bus qualifiers. Dependencies/integration: legacy flat CCU reset namespace. Risks/study notes: older naming style differs materially from later `RST_BUS_*` conventions, so generic code should not assume bus-reset semantics.
