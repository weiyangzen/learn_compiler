# Research: sources/bpf-next/arch/arm/include/debug/imx.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/debug/imx.S`
Purpose: i.MX low-level debug UART macros for the generic ARM debug path. Important symbols/config: `IMX_IO_P2V()` mirrors platform VA mapping logic, `UART_VADDR`, and macros `addruart`, `senduart`, `busyuart`; `waituartcts`/`waituarttxrdy` are empty. Dependencies/integration: includes `<asm/assembler.h>` and `imx-uart.h`, and is pulled in via `CONFIG_DEBUG_LL_INCLUDE` by `arch/arm/kernel/debug.S`. Risks/study: comment explicitly notes duplication with `hardware.h`; if VA mapping drifts, debug output breaks even though the real driver may still work.
