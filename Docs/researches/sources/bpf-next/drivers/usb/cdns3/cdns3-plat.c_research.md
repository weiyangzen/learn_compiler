# Research: sources/bpf-next/drivers/usb/cdns3/cdns3-plat.c

Source group: `group-003398-bd6298b1a645`
Grouped report: `Docs/researches/groups/group-003398-bd6298b1a645_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdns3-plat.c`
- Purpose: generic platform driver for Cadence USB3 DRD, wiring IRQ/MMIO/PHY resources into the common Cadence core and delegating role-specific logic.
- Important symbols:
  - `cdns3_plat_probe()`: gathers named IRQs/resources, optional wakeup IRQ, optional USB2/USB3 PHYs, powers PHYs on, and calls `cdns_init()`.
  - `set_phy_power_on/off()`: ordered PHY power sequencing.
  - PM helpers: `cdns3_controller_suspend/resume()`, runtime/system suspend ops, and optional platform-suspend callback dispatch via `cdns->pdata`.
- Dependencies:
  - Expects resources named by wrappers: `host`, `peripheral`, `otg`, `xhci`, `dev`, optional `wakeup`.
  - Uses Cadence core/DRD entrypoints from `core.h`, `drd.h`, and gadget export hooks.
- Integration role:
  - This is the main glue between wrapper-provided resources and the Cadence common core.
  - It sets `cdns->gadget_init = cdns3_gadget_init`, so gadget support is injected from this layer.
  - PM integrates generic controller handling with optional SoC-specific suspend hooks from platform data.
- Risks:
  - Suspend path powers PHYs off before marking `in_lpm`; any races with IRQ/wakeup handling would hit shared state.
  - Runtime PM is conditionally forbidden unless the wrapper sets `CDNS3_DEFAULT_PM_RUNTIME_ALLOW`.
  - Probe assumes both PHY handles can be obtained and initialized even when optional APIs are used; behavior depends on how absent PHYs are represented.
- Study notes:
  - This file is the hub for all wrappers in this subset.
  - Read it together with wrapper files to understand how named resources and `platform_data` quirks flow into the common driver.
