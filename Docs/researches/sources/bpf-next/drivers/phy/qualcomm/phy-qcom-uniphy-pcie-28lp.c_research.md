# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-uniphy-pcie-28lp.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-uniphy-pcie-28lp.c`
- Purpose: Qualcomm UNIPHY PCIe PHY driver for 28LP-style blocks on IPQ5018/IPQ5332, with fixed-rate pipe clock export and per-lane initialization sequences.
- Important symbols/config: `struct qcom_uniphy_pcie_data` describes lane spacing, PHY generation, init register list, and exported pipe-clock rate. `ipq5018_regs[]` and `ipq5332_regs[]` are the visible programming sequences.
- Dependencies/integration: generic PHY, bulk clocks, reset-control array, OF match data, and clock-provider support. `phy_pipe_clk_register()` exposes the pipe clock to downstream clock consumers.
- Runtime behavior: `power_on()` asserts/deasserts resets with fixed delays, enables all clocks, waits again, and writes the init sequence once per lane. `power_off()` simply disables clocks and reasserts reset.
- Risks/study notes: there is no readiness polling after initialization, so success means “sequence issued” rather than “link-capable”. The helper macro `phy_to_dw_phy()` refers to `struct qca_uni_pcie_phy`, which is not defined in this file; it is unused, but it is stale/broken if someone later tries to use it.
