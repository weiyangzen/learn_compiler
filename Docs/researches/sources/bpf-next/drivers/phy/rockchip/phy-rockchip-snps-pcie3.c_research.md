# Research: sources/bpf-next/drivers/phy/rockchip/phy-rockchip-snps-pcie3.c

Source group: `group-002987-7338dc48e6ca`
Grouped report: `Docs/researches/groups/group-002987-7338dc48e6ca_research.md`

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-snps-pcie3.c`
- **Purpose:** Synopsys PCIe 3.0 PHY driver for RK3568/RK3588, handling lane aggregation vs bifurcation, common-refclk lane mode, reset sequencing, and SRAM-init completion polling.
- **Important symbols/configuration:** `rockchip_p3phy_priv` stores SoC ops, GRF regmaps, reset, clocks, one PHY handle, parsed `data-lanes`, and optional `rockchip,rx-common-refclk-mode[]`. `rockchip_p3phy_ops` provides SoC-specific init (`rk3568_ops`, `rk3588_ops`). `rockchip_p3phy_set_mode()` only records RC vs EP submode; actual init does not branch on it. RK3588 adds pipe-GRF programming for PCIe 1-lane selection and per-lane RX common refclk bits.
- **Dependencies/integration role:** Uses generic PHY, `phy/pcie.h`, bulk clocks, optional reset `"phy"`, syscon phandles `rockchip,phy-grf` and optionally `rockchip,pipe-grf`. `data-lanes` DT contents determine aggregation/bifurcation behavior; absence defaults to aggregation. `rockchip,rx-common-refclk-mode` is optional and defaults enabled on all lanes for backward compatibility.
- **Risks:** `data-lanes` encoding is non-obvious from code alone; mode derivation relies on lane values like `3` and `4` to trigger RK3588 bifurcation bits, so DT mistakes can silently misconfigure topology. `priv->mode` is recorded but unused beyond validation, so EP/RC differences are currently not implemented. `dev_info()` logging of every lane during init may be noisy for production kernels.
- **Study notes:** The core flow is compact: parse DT -> enable clocks in `.init()` -> assert reset briefly -> run SoC-specific GRF programming -> deassert reset -> poll SRAM init done. The main thing to understand is how each SoC encodes lane topology in GRF bits, since the rest is straightforward bring-up.
