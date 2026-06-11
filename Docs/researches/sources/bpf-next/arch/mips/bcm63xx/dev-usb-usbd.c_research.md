# Research: sources/bpf-next/arch/mips/bcm63xx/dev-usb-usbd.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/dev-usb-usbd.c`
Purpose: register BCM63xx USB device controller and its DMA/IRQ resources. Important symbols: `NUM_MMIO`, `NUM_IRQ`, `bcm63xx_usbd_register()`, `"bcm63xx_udc"` platform device with DMA mask. Dependencies: SoC gating (6328/6368), regset/IRQ helpers, platform data copy via `platform_device_add_data`. Integration: optional board path when `board.has_usbd` is set. Study note: function returns `0` on unsupported SoCs instead of an error.
