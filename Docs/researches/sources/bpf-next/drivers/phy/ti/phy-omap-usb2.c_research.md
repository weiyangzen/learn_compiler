# Research: sources/bpf-next/drivers/phy/ti/phy-omap-usb2.c

Source group: `group-002991-4bd893d41e1e`
Grouped report: `Docs/researches/groups/group-002991-4bd893d41e1e_research.md`

## `sources/bpf-next/drivers/phy/ti/phy-omap-usb2.c`
- Purpose: TI OMAP/DRA/AM USB2 PHY driver combining generic PHY, legacy `usb_phy`, optional comparator hooks, and multiple power-control backends (`syscon-phy-power` or control module device).
- Key symbols: `struct omap_usb`, flags like `OMAP_USB2_CALIBRATE_FALSE_DISCONNECT` / `OMAP_USB2_DISABLE_CHRG_DET`, `omap_usb_init()/exit()`, `omap_usb_power_on/off()`, `omap_usb2_set_comparator()`, and per-compatible `usb_phy_data`.
- Dependencies/integration/risk: depends on clocks (`wkupclk`, optional `refclk`), syscon or `ctrl-module`, runtime PM, `usb_add_phy_dev()`, and OF match data; `omap_usb2_init_errata()` adds AM65x SR1.0 charger-detect workaround based on SoC revision. Risks are mixed legacy/new PHY APIs, fallback to old DT clock names, and power control split across syscon or helper driver, which complicates debugging.
