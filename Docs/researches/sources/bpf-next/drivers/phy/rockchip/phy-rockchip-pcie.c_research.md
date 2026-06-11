# Research: sources/bpf-next/drivers/phy/rockchip/phy-rockchip-pcie.c

Source group: `group-002987-7338dc48e6ca`
Grouped report: `Docs/researches/groups/group-002987-7338dc48e6ca_research.md`

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-pcie.c`
- **Purpose:** RK3399 PCIe PHY driver managing up to four logical lanes backed by one GRF-controlled PHY block. It exposes one or four PHY handles depending on `#phy-cells`, and reference-counts shared init/power sequencing.
- **Important symbols/configuration:** `rockchip_pcie_data` supplies GRF offsets for config, status, and lane-off registers; only `rk3399_pcie_data` is present. `rockchip_pcie_phy` stores shared reset/clock state plus per-lane `phys[]`. `phy_wr_cfg()` performs the PHY config write handshake through GRF. `rockchip_pcie_phy_power_on()` deasserts reset, waits for `PHY_PLL_LOCKED`, programs clock test/SCC settings, waits for PLL output state change, then waits for relock.
- **Dependencies/integration role:** Depends on parent syscon (`syscon_node_to_regmap(dev->parent->of_node)`), generic PHY framework, one reset `"phy"`, and enabled ref clock `"refclk"`. `rockchip_pcie_phy_of_xlate()` maps `#phy-cells` arguments to individual lane PHY objects.
- **Risks:** Shared counters `pwr_cnt` and `init_cnt` serialize state via `pcie_mutex`, but the design assumes all lane PHYs share one reset and one PLL; per-lane misuse can affect all consumers. Poll timeouts are intentionally heuristic (“large enough”); failures leave only coarse diagnostics. `rockchip_pcie_phy_exit()` is effectively a no-op aside from decrementing `init_cnt`.
- **Study notes:** The file is small enough to trace completely. Focus on the two-tier model: per-lane API objects, one shared hardware block. The key hardware contract is hidden behind GRF writes rather than MMIO, so understanding `FIELD_PREP_WM16()`-based writes is central.
