# Research: sources/bpf-next/drivers/usb/host/xhci-plat.c

Source group: `group-003439-829b55960094`
Grouped report: `Docs/researches/groups/group-003439-829b55960094_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-plat.c`
- Purpose: generic platform-bus glue for xHCI controllers, with support for per-platform quirk callbacks and property-driven quirk flags.
- Important symbols/config: `struct xhci_driver_overrides` with extra private storage, `xhci_plat_priv_*` helpers, OF match data for generic/Marvell/Broadcom variants, exported `xhci_plat_probe()`/`xhci_plat_remove()`, and PM ops `xhci_plat_pm_ops`.
- Dependencies: generic xHCI core, clocks/reset/runtime PM, OF/ACPI/device properties, USB PHY API, sideband support, and optional MVEBU quirk hook.
- Integration role: constructs platform HCD/shared HCD, pulls quirk bits from `struct xhci_plat_priv` and ancestor firmware properties, manages optional PHY/clock/reset resources, and provides common suspend/resume logic for many SoC-specific frontends.
- Risks: resource management spans multiple optional subsystems; suspend/resume behavior changes if `XHCI_SUSPEND_RESUME_CLKS` is set and if sideband mode is active; ancestor property walk means quirks can come from parent or grandparent devices, which is powerful but easy to overlook.
- Study notes: `xhci_generic_plat_probe()` first finds a firmware-visible or PCI ancestor to use as `sysdev`; per-platform drivers usually just supply `of_match` data and reuse this file’s probe/remove/PM machinery.
