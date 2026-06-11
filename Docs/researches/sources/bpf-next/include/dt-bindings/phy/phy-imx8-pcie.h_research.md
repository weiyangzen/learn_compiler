# Research: sources/bpf-next/include/dt-bindings/phy/phy-imx8-pcie.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/phy/phy-imx8-pcie.h`
Purpose: i.MX8 PCIe refclk pad mode selectors. Important symbols: `IMX8_PCIE_REFCLK_PAD_UNUSED`, `...INPUT`, `...OUTPUT`. Dependencies/integration: used by i.MX8 PCIe PHY/controller DT properties to describe board clock topology. Risks/study notes: incorrect pad mode can break shared-clock designs or drive a clock onto a line expected to be input-only.
