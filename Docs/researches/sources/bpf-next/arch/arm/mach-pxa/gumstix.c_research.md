# Research: sources/bpf-next/arch/arm/mach-pxa/gumstix.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/gumstix.c`
Purpose: legacy Gumstix machine file that wires flash, MMC, USB gadget VBUS glue, Bluetooth reset, UARTs, and optional EPD expansion boards. Key symbols/config: MTD partitions in `gumstix_partitions`, `gumstix_mmc_init()`, `gumstix_udc_init()` via `"gpio-vbus"`, Bluetooth 32kHz bring-up in `gumstix_setup_bt_clock()`, weak hooks `am200_init()/am300_init()`, and `MACHINE_START(GUMSTIX, ...)`. Dependencies/integration: depends on `pxa25x_*` machine plumbing, `pxa_set_*` device helpers, GPIO software node data, and optional configs like `CONFIG_MMC_PXA`, `CONFIG_USB_PXA25X`, `CONFIG_BT`. Risks/study notes: expansion board init is unconditional and detection-free; Bluetooth clock handling assumes buggy older bootloaders are common; USB gadget glue is modelled as a separate platform device rather than board-specific UDC pdata.
