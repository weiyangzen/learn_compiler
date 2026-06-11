# Research: sources/bpf-next/arch/arm/include/debug/imx-uart.h

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/debug/imx-uart.h`
Purpose: SoC/port selection table for i.MX early debug UARTs. Important symbols/config: per-SoC `IMX*_UART{n}_BASE_ADDR`, token-pasting helpers like `IMX6UL_UART_BASE(n)`, and final `UART_PADDR` chosen by `CONFIG_DEBUG_IMX*_UART` plus `CONFIG_DEBUG_IMX_UART_PORT`. Dependencies/integration: consumed by low-level debug assembly such as `imx.S` before full serial driver init. Risks/study: entirely macro-driven, so invalid port/Kconfig combinations fail at preprocess time or leave `UART_PADDR` undefined; address correctness is ABI-critical for early boot logging.
