# Research: sources/bpf-next/drivers/usb/host/bcma-hcd.c

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/host/bcma-hcd.c`
- Purpose: BCMA bus glue that powers up Broadcom USB cores and instantiates child platform HCD devices (EHCI/OHCI or OF-populated controllers).
- Important symbols/config: `bcma_hcd_device`, `bcma_wait_bits()`, MIPS/ARM/Northstar init paths (`bcma_hcd_usb20_old_arm_init`, `bcma_hcd_usb20_ns_init`, `bcma_hcd_usb30_init`), and `bcma_hcd_create_pdev()` for synthetic `ehci-platform` / `ohci-platform` devices.
- Dependencies/integration: depends on BCMA core accessors, GPIO-regulated VBUS, OF child population, and platform HCD drivers; registered as a `bcma_driver` matching `BCMA_CORE_USB20_HOST`, `BCMA_CORE_NS_USB20`, and `BCMA_CORE_NS_USB30`.
- Risks: much of the initialization is raw register sequencing with chip/revision-specific magic constants; old USB2 init diverges by architecture; probe builds child devices dynamically, so partial failure cleanup matters.
- Study notes: the key split is between “old USB2 host core” creating EHCI/OHCI platform devices and Northstar/USB3 paths using OF child population instead.
