# Research: sources/bpf-next/include/dt-bindings/clock/sun50i-h616-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun50i-h616-ccu.h`
Purpose: Allwinner H616 main CCU binding. Important symbols: GPU split into `GPU0/GPU1`, many USB PHY/OHCI/EHCI clocks, dual TV/LCD outputs, and `CLK_PLL_SYSTEM_32K`. Dependencies/integration: shared ABI for H616 CCU provider and peripheral DT nodes. Risks/study: several similar multimedia/display clocks exist in parallel; names, not numeric proximity, distinguish output channel and bus role.
