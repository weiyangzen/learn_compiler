# Research: sources/bpf-next/drivers/phy/amlogic/phy-meson-axg-pcie.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/amlogic/phy-meson-axg-pcie.c`
- Purpose: AXG PCIe PHY controller driver that wraps the shared `"analog"` PHY and a tiny local control register block.
- Important symbols: `MESON_PCIE_REG0` fields encode common clock, port selection, PHY clock, and powerdown; `MESON_PCIE_PHY_INIT` forces “two x1” plus common refclk. `phy_axg_pcie_reset()` resets both child analog PHY and external reset lines with 500 us delays.
- Dependencies: regmap MMIO, reset controller array, child `"analog"` PHY, generic PHY API. DT compatible is `"amlogic,axg-pcie-phy"`.
- Integration role: higher-level PCIe host code talks to this PHY; this driver initializes local mode bits, delegates analog init/power/reset to the child, and controls powerdown bit.
- Risks: hardcoded `MESON_PCIE_TWO_X1`/common-refclk configuration may only fit one topology. Very little validation around reset topology. No separate clock resource here, so correctness depends on surrounding hardware/boot state.
- Study notes: init path is simple: `phy_init(analog)`, write `MESON_PCIE_PHY_INIT`, reset external lines; power toggles only `MESON_PCIE_POWERDOWN`.
