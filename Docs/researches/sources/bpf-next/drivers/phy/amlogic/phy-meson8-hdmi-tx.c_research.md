# Research: sources/bpf-next/drivers/phy/amlogic/phy-meson8-hdmi-tx.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/amlogic/phy-meson8-hdmi-tx.c`
- Purpose: HDMI TX PHY driver for Meson8-family SoCs using HHI syscon writes and vendor-derived magic values.
- Important symbols: `phy_meson8_hdmi_tx_power_on()` chooses `hdmi_ctl0` based on TMDS clock threshold `2970 MHz`, writes `HHI_HDMI_PHY_CNTL0`, then pulses `HHI_HDMI_PHY_CNTL1` reset three times with delays. `power_off()` writes another fixed control word.
- Dependencies: parent syscon regmap, TMDS clock, generic PHY API. Compatible is `"amlogic,meson8-hdmi-tx-phy"`.
- Integration role: HDMI encoder/display pipeline consumer uses this PHY to power the analog transmitter around mode sets.
- Risks: almost entirely magic-value driven; comments explicitly state missing documentation. Probe fetches but does not otherwise use the MMIO resource except as a presence check.
- Study notes: this file is mainly about sequencing and clock-rate split, not about reusable field-level register programming.
