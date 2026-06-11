# Research: sources/bpf-next/include/dt-bindings/clock/sun8i-a23-a33-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun8i-a23-a33-ccu.h`
Purpose: Allwinner A23/A33 CCU binding. Important symbols: bus gates for MIPI/SS/DMA/MMC/NAND/etc., module clocks for MMC/SPI/I2S/USB, DRAM/display clocks, and DSI/GPU-specific outputs. Dependencies/integration: used by A23/A33 CCU provider and consumers. Risks/study: compared with larger SoCs, the export surface is trimmed; absent clocks should not be inferred to exist just because related families appear on other sunxi parts.
