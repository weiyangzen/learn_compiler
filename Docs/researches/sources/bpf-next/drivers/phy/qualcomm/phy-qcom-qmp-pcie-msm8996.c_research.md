# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcie-msm8996.c

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcie-msm8996.c`
- Purpose: QMP PCIe PHY driver for MSM8996, structured as one common QMP block plus up to three child-lane PHYs, each with its own pipe clock provider.
- Important symbols: local `qmp_phy_cfg` packages init tables plus required clocks/resets/regulators; `qmp_phy` is the per-lane object; `qcom_qmp` holds shared resources and the common-block refcount; `qmp_pcie_msm8996_serdes_init()` and `qmp_pcie_msm8996_power_on()` implement common/lane bring-up.
- Init model: common init enables regulators, toggles bulk resets, enables clocks, and powers the common block; lane power-on initializes SerDes, deasserts the lane reset, enables the lane pipe clock, applies TX/RX/PCS tables, exits power-down/reset, and polls PCS status. PHY ops use only `.power_on/.power_off`, so helper wrappers perform both init+power-on and power-off+exit.
- Dependencies/integration: expects child DT nodes for each lane with TX/RX/PCS resources, child clocks, and child resets; registers a fixed-rate 125 MHz pipe clock per child using its `clock-output-names`; relies on shared `phy-qcom-qmp-common.h` tables.
- Risks: `qmp_pcie_msm8996_com_exit()` writes start/reset/power-down bits in a counterintuitive order during teardown, which is hard to reason about; the driver assumes the number and ordering of child nodes/resources exactly match hardware layout; there is no runtime PM or abstraction for per-lane error recovery.
- Study notes: this file is a good example of pre-combo QMP structure: shared resource refcounting plus separate lane objects, all driven by large init tables and register-layout indirection.
