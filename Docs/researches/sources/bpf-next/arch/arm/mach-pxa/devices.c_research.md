# Research: sources/bpf-next/arch/arm/mach-pxa/devices.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/devices.c`
Purpose: central registry of legacy PXA platform devices and helper registration functions. Key symbols/config: `pxa_register_device()`, resource tables and `platform_device` instances for MCI, UDC, framebuffer, UARTs, I2C/I2S, RTC, PWM, SSP, OHCI, GPIO, DMA, and watchdog registration via `pxa_register_wdt()`. Dependencies/integration: board files call helpers like `pxa_set_mci_info()`, `pxa_set_fb_info()`, `pxa_set_*uart_info()`, `pxa_set_ohci_info()`; SoC init code adds the device arrays conditionally by CPU family. Risks/study notes: most addresses/IRQs are hard-coded legacy board-file data; `pxa_set_hwuart_info()` silently ignores non-PXA255 hardware; this file is the key map between logical device names and the platform buses older drivers expect.
