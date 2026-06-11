# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_usb_usbd.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_usb_usbd.h`
Purpose: platform-data contract for BCM63xx USB device-mode controller registration. `struct bcm63xx_usbd_platform_data` exposes `use_fullspeed` and `port_no`, and `bcm63xx_usbd_register()` integrates board wiring and PHY selection with the USBD driver. Risks/study: the API assumes per-port registration on multi-PHY chips; wrong `port_no` or speed policy would misprogram straps/UTMI settings.
