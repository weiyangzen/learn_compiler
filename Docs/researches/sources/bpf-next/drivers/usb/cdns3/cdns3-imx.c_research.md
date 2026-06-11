# Research: sources/bpf-next/drivers/usb/cdns3/cdns3-imx.c

Source group: `group-003398-bd6298b1a645`
Grouped report: `Docs/researches/groups/group-003398-bd6298b1a645_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdns3-imx.c`
- Purpose: NXP i.MX glue layer around the Cadence core, handling non-core resets/clocks/register setup, child platform-device creation, and platform suspend/resume hooks.
- Important symbols:
  - `struct cdns_imx`: owns non-core MMIO block, bulk clocks, and populated child device.
  - `cdns_imx_noncore_init()`: waits for PHY clock-valid bits, asserts/deasserts resets, sets OTG mode and interrupt enables.
  - `cdns_imx_platform_suspend()`: host-role-specific platform PM sequence using Cadence OTG/xHCI sideband registers.
  - `cdns_imx_pdata`: injects `platform_suspend` callback and default PM-runtime quirk into the child `cdns,usb3` device.
- Dependencies:
  - Linux clock bulk API, runtime PM, `of_platform_populate`, polling helpers, and Cadence core structures via `core.h`.
  - Uses auxiliary OF data to attach `cdns3_platform_data` to the spawned child.
- Integration role:
  - Parent SoC wrapper that prepares the surrounding PHY/power domain so the generic Cadence core driver can bind as a child.
  - Supplies SoC-specific suspend/resume sequencing back into the common platform driver.
- Risks:
  - `cdns_imx_platform_suspend()` only acts in host role; gadget/OTG cases are intentionally no-ops here.
  - Resume relies on power-loss detection via reset bits; if that heuristic is wrong, non-core reinit may be skipped or repeated incorrectly.
  - Polling timeouts only warn in many cases, so partial-resume situations may continue.
- Study notes:
  - The split is important: this file handles non-core wrapper state, while the generic child platform driver handles the Cadence controller itself.
  - Watch `cdns_imx_auxdata` and `cdns_imx_pdata`; that is the bridge into the common `cdns3-plat.c` path.
