# Research: sources/bpf-next/drivers/phy/renesas/phy-rcar-gen3-pcie.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/renesas/phy-rcar-gen3-pcie.c`
- Purpose: minimal Renesas R-Car Gen3 PCIe PHY driver for R8A77980-style hardware with a single power-down control bit.
- Important symbols/config: `PHY_CTRL` and `PHY_CTRL_PHY_PWDN` are the only visible hardware controls. `rcar_gen3_phy_pcie_modify_reg()` wraps read-modify-write under a spinlock.
- Dependencies/integration: generic PHY, platform MMIO, runtime PM enablement, and one compatible in the match table.
- Runtime behavior: `.power_on` clears `PHY_PWDN`; `.power_off` sets it. Probe enables runtime PM, creates one PHY, and registers a simple OF provider.
- Risks/study notes: the driver has no clock/reset/regulator handling and no status polling, so it assumes the surrounding PCIe controller or power domain infrastructure handles everything else. Runtime PM is enabled manually in probe/remove, but there are no device PM callbacks in this file.
