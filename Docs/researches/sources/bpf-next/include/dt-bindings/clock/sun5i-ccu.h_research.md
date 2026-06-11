# Research: sources/bpf-next/include/dt-bindings/clock/sun5i-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun5i-ccu.h`
Purpose: Allwinner sun5i-era CCU binding for early low-end SoCs. Important symbols: classic AHB/APB gate layout, module clocks, DRAM gates, and display/video clocks, ending with `CLK_IEP`. Dependencies/integration: DT consumers use these IDs with the sun5i CCU provider. Risks/study: numbering mirrors old hardware register order, so gaps and nonzero starts are part of the ABI.
