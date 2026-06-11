# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-common.h

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-common.h`
- Purpose: shared table format and write helpers for QMP PHY drivers.
- Important symbols: `struct qmp_phy_init_tbl` stores register `offset`, `val`, debug `name`, and `lane_mask`; `QMP_PHY_INIT_CFG` and `QMP_PHY_INIT_CFG_LANE` generate entries; `qmp_configure_lane()` filters entries by lane mask and writes them; `qmp_configure()` is the all-lanes wrapper.
- Dependencies/integration: requires `struct device`, MMIO `writel()`, and is used by large table-driven drivers like `phy-qcom-qmp-combo.c` and `phy-qcom-qmp-pcie-msm8996.c`.
- Risks: no readback/verification, no delay support, and `name` is a mutable `char *` even though macro instances are string literals.
- Study notes: lane masks are the only mechanism here for per-lane divergence; everything else assumes callers already selected the correct table and base address.
