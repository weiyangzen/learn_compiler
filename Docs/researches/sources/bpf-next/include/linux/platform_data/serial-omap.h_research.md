# Research: sources/bpf-next/include/linux/platform_data/serial-omap.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/serial-omap.h`
Purpose: OMAP UART platform-data header. Key symbols: driver/TTY names and `struct omap_uart_port_info` with DMA settings, clock rate, flags, autosuspend timing, context-loss callback, and wakeup control callback. Integration role is parameterizing each UART port instance for DMA and PM. Risks/study: DMA RX timeout/poll parameters materially change behavior and should be traced into the driver.
