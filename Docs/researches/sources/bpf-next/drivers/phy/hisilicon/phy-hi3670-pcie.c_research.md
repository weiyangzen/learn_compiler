# Research: sources/bpf-next/drivers/phy/hisilicon/phy-hi3670-pcie.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/hisilicon/phy-hi3670-pcie.c`
- Purpose: PCIe PHY driver for Kirin 970. It controls PLL setup, power/clock/isolation sequencing, NOC idle state, eye parameters, and PHY/controller interaction through both direct MMIO and regmaps owned elsewhere.
- Important symbols/configuration: `struct hi3670_pcie_phy`, `hi3670_pcie_phy_power_on/off()`, `hi3670_pcie_pll_init()`, `hi3670_pcie_pll_ctrl()`, `hi3670_pcie_natural_cfg()`, `hi3670_pcie_noc_power()`, `hi3670_pcie_set_eyeparam()`. DT property `hisilicon,eye-diagram-param` provides five optional tuning values.
- Dependencies/integration: Pulls syscon regmaps by compatible string, several clocks, direct MMIO, and at init dynamically looks up the sibling PCIe controller device to borrow the APB regmap. Built-in platform driver indicates early/always-present usage.
- Risks/study notes: Cross-driver dependency on the PCIe controller probe is a major integration constraint. `power_off()` intentionally does not disable all clocks because of known critical-clock issues, so shutdown is incomplete by design. Several loops/polls use short fixed timeouts; failures imply platform sequencing bugs, not just local misconfig.
