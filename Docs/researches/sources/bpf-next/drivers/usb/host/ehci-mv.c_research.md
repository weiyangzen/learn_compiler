# Research: sources/bpf-next/drivers/usb/host/ehci-mv.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-mv.c`
- Purpose/key symbols: Marvell EHCI platform glue with private `struct ehci_hcd_mv` for mode (`MV_USB_MODE_HOST`/`OTG`), MMIO bases, optional OTG PHY, generic PHY, clock, and board `set_vbus()` hook. `mv_ehci_enable()/disable()` sequence clock+PHY, `mv_ehci_reset()` wraps `ehci_setup()` and applies HSIC port-test toggling, and probe computes capability/operational register windows via `U2x_CAPREGS_OFFSET` and `CAPLENGTH_MASK`.
- Dependencies/integration/risks: Integrates with platform data (`mv_usb_platform_data`), DT phy mode, generic PHY/clock frameworks, OTG transceiver registration, and core `ehci_init_driver()` via `platform_overrides.extra_priv_size`. Risks are split host/OTG paths with different power ownership, HSIC magic bits (`BIT(25)`, clearing bits 31:30) that are hardware-specific, and enable/disable asymmetry if OTG or VBUS setup fails mid-probe.
