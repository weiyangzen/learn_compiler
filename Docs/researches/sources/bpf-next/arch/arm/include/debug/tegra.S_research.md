# Research: sources/bpf-next/arch/arm/include/debug/tegra.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/debug/tegra.S`
Purpose: NVIDIA Tegra early debug backend with dynamic UART selection/probing. Important symbols/config: many physical bases, `checkuart` helper, `UART_VIRTUAL_BASE`, optional ODMDATA-based auto-selection, and persistent `tegra_uart_config` state shared between decompressor/kernel builds. Dependencies/integration: mixes early hardware probing with generic 8250-like send/wait macros. Risks/study: this is one of the most stateful debug backends; it relies on reset/clock registers, writable storage in early text for zImage, and validity checks to avoid touching unusable UARTs.
