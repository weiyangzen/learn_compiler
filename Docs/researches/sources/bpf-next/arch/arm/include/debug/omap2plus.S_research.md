# Research: sources/bpf-next/arch/arm/include/debug/omap2plus.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/debug/omap2plus.S`
Purpose: OMAP/Zoom low-level debug helper with runtime-configured UART base. Important symbols/config: `omap_uart_phys/virt/lsr` state in `.data`, `ZOOM_UART_*`, `UART_OFFSET`, and macros that cache discovered UART addresses/LSR offsets. Dependencies/integration: uses `<linux/serial_reg.h>` and feeds standard debug macros. Risks/study: self-relocating address math is subtle; the macro mutates persistent state, so early initialization order matters.
