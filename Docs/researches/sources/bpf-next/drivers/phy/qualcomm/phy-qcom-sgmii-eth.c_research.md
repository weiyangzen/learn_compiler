# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-sgmii-eth.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-sgmii-eth.c`
- Purpose: Qualcomm DWMAC SGMII PHY driver for Ethernet SerDes operation on SA8775P-class hardware.
- Important symbols/config: two hard-coded calibration routines, `qcom_dwmac_sgmii_phy_init_1g()` and `qcom_dwmac_sgmii_phy_init_2p5g()`, program PLL/TX/RX/PCS blocks for 1.25 Gbps and 3.125 Gbps operation. Interface mode is tracked in `struct qcom_dwmac_sgmii_phy_data`.
- Dependencies/integration: uses `regmap` over MMIO, a single `sgmi_ref` clock, generic PHY `.set_mode/.validate/.calibrate`, and the QMP V5 PCS/QSERDES register headers.
- Runtime behavior: `power_on()` enables the reference clock then runs the calibration sequence for `PHY_INTERFACE_MODE_SGMII`, `1000BASEX`, or `2500BASEX`; readiness is checked via `regmap_read_poll_timeout()` on COM/PCS bits. `set_mode()` recalibrates in-place if the PHY is already powered.
- Risks/study notes: the driver is almost entirely magic-register programming with no reset/regulator management and only one compatible. Any register drift across SoC revisions would require a new sequence rather than parameterization. `power_off()` performs a minimal PCS reset sequence but does not restore full defaults.
