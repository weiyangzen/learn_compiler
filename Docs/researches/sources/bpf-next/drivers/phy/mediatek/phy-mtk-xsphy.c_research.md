# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-xsphy.c

Source group: `group-002978-c11dc3c4005e`
Grouped report: `Docs/researches/groups/group-002978-c11dc3c4005e_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-xsphy.c`
Purpose: MediaTek XS-PHY driver for USB3.1 Gen2-era hardware, covering USB2 plus USB3/PCIe/SGMII type selection with lighter functionality than `phy-mtk-tphy.c`.

Important symbols/configuration:
- `struct xsphy_instance` holds per-port state: port base, single `ref_clk`, type-switch syscon, test/eFuse knobs, and USB2 eye parameters.
- `struct mtk_xsphy` holds the shared U3 global base, child PHY list, and slew-rate calibration coefficients.
- USB2 lifecycle is implemented via `u2_phy_instance_init/power_on/power_off/set_mode` plus `u2_phy_slew_rate_calibrate()`.
- `phy_parse_property()` reads DT overrides, including HQA-style eFuse tuning values.
- `phy_type_syscon_get()` and `phy_type_set()` optionally program a shared mux between USB3/PCIe/SGMII.

Dependencies:
- Generic PHY framework, DT child nodes with one-cell type arguments, single per-port `"ref"` clock, optional global MMIO region for shared U3 settings, optional syscon/regmap, and `phy-mtk-io.h`.

Integration role:
- Similar to `phy-mtk-tphy.c` but for XS-PHY hardware layout: it provides child PHYs that consumers specialize by passing `PHY_TYPE_USB2/USB3/PCIE/SGMII`.

Risks:
- Fewer safeguards than `phy-mtk-tphy.c`: no nvmem-backed eFuse flow, and property values are written directly if nonzero.
- `glb_base` is optional at probe time, but `u3_phy_props_set()` assumes it exists when USB3 eFuse properties are used.
- Only USB2 has power hooks; other modes mostly rely on one-time init/type muxing.

Study notes:
- Compare with `phy-mtk-tphy.c`: same generic PHY/provider pattern, but reduced protocol coverage and simpler bank model.
- The split between per-port `port_base` and shared `glb_base` is essential for following U3 property programming.
