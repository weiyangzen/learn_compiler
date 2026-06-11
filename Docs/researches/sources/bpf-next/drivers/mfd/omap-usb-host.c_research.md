# Research: sources/bpf-next/drivers/mfd/omap-usb-host.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/omap-usb-host.c`
- Purpose: OMAP USB host core/MFD driver that owns the UHH block, parses platform/DT port configuration, manages clocks/runtime PM, and instantiates EHCI/OHCI child devices.
- Important symbols/config: `struct usbhs_hcd_omap` holds revision, mapped UHH base, port-count-derived clock arrays, and `usbhs_omap_platform_data`; `port_modes[]` maps DT `portN-mode` strings to `enum usbhs_omap_port_mode`; `OMAP_USBHS_REV1/REV2` switch register programming and default port counts.
- Dependencies: Linux platform/MFD/runtime-PM/clk/DT APIs, `usb-omap` platform data, and local TLL helpers from `omap-usb.h` (`omap_tll_init/enable/disable`).
- Integration role: `usbhs_omap_probe()` reads/creates pdata, initializes TLL, detects revision, acquires per-port clocks, programs `UHH_HOSTCONFIG`, then either `of_platform_populate()`s `ti,ehci-omap`/`ti,ohci-omap3` children or allocates legacy platform children manually.
- Risks: runtime PM calls ignore `pm_runtime_get_sync()` return values; `pm_runtime_disable()` on error paths does not visibly undo partial setup beyond devm cleanup; child creation depends on named resources (`ehci`, `ohci`, `*-irq`) being exact.
- Study notes: `omap_usbhs_rev1_hostconfig()` mostly controls ULPI bypass/connect bits for OMAP3, while `omap_usbhs_rev2_hostconfig()` encodes per-port TLL/HSIC mode fields for OMAP4+; init ordering matters because the driver is registered with `fs_initcall_sync()` specifically before EHCI/OHCI.
