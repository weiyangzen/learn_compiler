# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-ipq806x-usb.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-ipq806x-usb.c`
- Purpose: Qualcomm IPQ806x USB PHY driver covering both HS and SS blocks, with SS support including CR-bus reads/writes to internal SSPHY registers for equalization and deemphasis tuning.
- Important symbols: local `struct usb_phy`, helpers `usb_phy_write_readback()`, `usb_ss_write_phycreg()`, `usb_ss_read_phycreg()`, HS/SS init-exit paths, and `struct phy_drvdata` used as OF match data to select ops and required ref-clock rate.
- Dependencies/integration: uses platform MMIO, `"ref"` and optional `"xo"` clocks, device properties `qcom,rx-eq`, `qcom,tx-deamp_3_5db`, `qcom,mpll`, and the generic PHY provider API.
- Risks/study notes: `clk_set_rate()` on the ref clock is not checked. The SS exit path comment says TEST_POWERDOWN should be set for retention, but the visible write passes `0x0`, so comment and code disagree. The driver also uses raw `devm_ioremap()` after `platform_get_resource()` rather than `devm_ioremap_resource()`.
