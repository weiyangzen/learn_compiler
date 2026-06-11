# Research: sources/bpf-next/include/dt-bindings/clock/sun8i-a83t-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun8i-a83t-ccu.h`
Purpose: Allwinner A83T CCU IDs. Important symbols: dual CPU cluster roots `CLK_C0CPUX`/`CLK_C1CPUX`, bus gates, module clocks, DRAM gates, HDMI/MIPI/GPU subclocks. Dependencies/integration: CCU driver and DTS rely on this flat mapping. Risks/study: cluster split and GPU subclock triplet (`CORE/MEMORY/HYD`) are the notable SoC-specific details to track.
