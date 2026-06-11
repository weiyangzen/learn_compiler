# Research: sources/bpf-next/drivers/usb/host/ehci-omap.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-omap.c`
- Purpose/key symbols: TI OMAP3/4 EHCI glue with per-port `usb_phy` tracking in `struct omap_hcd`; probe obtains parent-supplied `usbhs_omap_platform_data`, powers PHY ports according to `pdata->port_mode[]`, enables runtime PM, and writes `EHCI_INSNREG04_DISABLE_UNSUSPEND` to suppress an undocumented unsuspend-on-stop behavior. `ehci_omap_overrides` only extends EHCI private storage.
- Dependencies/integration/risks: Tied to `usb-omap` platform data, DT `phys` phandles, runtime PM, DMA mask coercion, and port-mode constants such as `OMAP_EHCI_PORT_MODE_PHY`. Main risks are hard dependency on parent platform data, lack of return-value checking for `usb_phy_init()/usb_phy_set_suspend()`, and silicon-specific undocumented register programming.
