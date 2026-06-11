# Research: sources/bpf-next/include/dt-bindings/clock/sun6i-a31-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun6i-a31-ccu.h`
Purpose: Allwinner A31 CCU binding. Important symbols: AHB1/APB1/APB2 gates, rich MMC sample/output clocks, multiple USB PHYs, DRAM display/media gates, MIPI DSI/CSI DPHY, and GPU subclocks (`CORE/MEMORY/HYD`). Dependencies/integration: used by A31 CCU and peripheral DTS nodes. Risks/study: multiple similar display/media engines (`BE/FE/DEU/DRC`) make semantic confusion easy; the macro names are the only reliable classifier.
