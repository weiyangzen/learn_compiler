# Research: sources/bpf-next/drivers/usb/host/ohci-omap.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-omap.c`
- OMAP-specific bus glue that layers clock/power/transceiver setup and optional OTG/HNP behavior around the generic OHCI core.
- Important symbols/config: private `struct ohci_omap_priv`, `omap_ohci_clock_power()`, `start_hnp()`, `ohci_omap_reset()`, probe/remove, PM hooks, and `omap_overrides` overriding `.reset` plus `extra_priv_size`; uses platform data `struct omap_usb_config`.
- Dependencies/integration: consumes OMAP clocks, GPIOs, OTG PHY APIs, platform data callbacks (`ocpi_enable`, `lb_reset`, `transceiver_power`), then delegates to `ohci_setup()`/`usb_add_hcd()`. Risks/study notes: strong dependence on legacy machine checks and platform callbacks, plus clock/PHY ordering and board-specific root-hub power tweaks.
