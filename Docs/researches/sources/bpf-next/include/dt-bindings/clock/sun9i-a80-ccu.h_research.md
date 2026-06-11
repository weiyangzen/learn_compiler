# Research: sources/bpf-next/include/dt-bindings/clock/sun9i-a80-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun9i-a80-ccu.h`
Purpose: Allwinner A80 top-level CCU binding. Important symbols: dual CPU clusters, NAND/MMC/SPI/audio/display/media/GPU/SATA/MIPI clocks, and broad bus-gate coverage separated from functional clocks. Dependencies/integration: consumed by the A80 CCU driver and SoC DTS. Risks/study: this SoC exports many display/media roots as standalone clocks; bus gates alone are not enough for bring-up.
