# Research: sources/bpf-next/drivers/phy/spacemit/phy-k1-pcie.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/spacemit/phy-k1-pcie.c`
- Purpose: complex K1 PHY provider covering one combo PCIe/USB3 PHY and two PCIe-only PHYs, with shared TX/RX termination calibration.
- Important symbols: private PLL clock implemented with `clk_hw`; combo-PHY mode selection via `k1_combo_phy_sel()` and PMU regmap; calibration path `k1_pcie_combo_phy_calibrate()` populates static global `k1_phy_rterm`; `k1_pcie_combo_phy_xlate()` uses a phandle argument to lock the combo PHY into `PHY_TYPE_PCIE` or `PHY_TYPE_USB3`.
- Dependencies/config: combo PHY needs `"spacemit,apmu"` syscon and extra PCIe app clocks/resets (`dbi`, `mstr`, `slv`) for probe-time calibration; all PHYs need a `"phy"` reset deasserted at probe; DT `num-lanes` can reduce lanes.
- Integration role: central PHY block for K1 PCIe and USB3 controllers; also exports a per-PHY PLL clock internally for enable sequencing.
- Risks/study notes: calibration state is a static global, so behavior is cross-instance/global rather than per-device. Probe ordering is enforced with `-EPROBE_DEFER` for non-combo PHYs until calibration exists. `k1_combo_phy_sel()` uses `!regmap_test_bits(...) == usb`, which is compact but easy to misread during review.
