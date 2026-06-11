# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-ipq806x-sata.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-ipq806x-sata.c`
- Purpose: Qualcomm IPQ806x SATA PHY driver that programs a small set of tuning fields for SSC, TX pre-emphasis/amplitude, RX EQ, and PHY reset release.
- Important symbols: `struct qcom_ipq806x_sata_phy`, `SATA_PHY_P0_PARAM*` registers/macros, and `qcom_ipq806x_sata_phy_init()/exit()`.
- Dependencies/integration: uses MMIO, a probe-time enabled `"cfg"` clock, generic PHY creation, and OF matching.
- Risks/study notes: the sequence is simple and mostly unchecked; there are no calibration or lock-status polls. Tuning values are fixed in code, so board/SoC variance is not exposed here.
