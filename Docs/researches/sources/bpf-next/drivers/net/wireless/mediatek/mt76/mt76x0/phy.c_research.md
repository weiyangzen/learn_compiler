# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/phy.c

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/phy.c`
- Purpose: core MT76x0 PHY/RF control implementation: RF CSR access, channel/bandwidth programming, power calibration, AGC updates, temperature/TSSI handling, and periodic calibration work.
- Important symbols: RF accessors `mt76x0_rf_*`; channel path `mt76x0_phy_set_channel`; init path `mt76x0_phy_init` / `mt76x0_phy_rf_init`; calibration routines `mt76x0_phy_calibrate`, `mt76x0_phy_tssi_*`, `mt76x0_phy_temp_sensor`, `mt76x0_phy_calibration_work`.
- Dependencies: shared `mt76x02` PHY/MCU helpers, EEPROM-derived calibration state, large static tables from `initvals*.h`, mutex-protected direct RF CSR access for MMIO, and MCU register-pair proxy access for USB.
- Integration role: this is the main radio-control engine for MT76x0. It turns channel definitions and EEPROM state into concrete BBP/RF/MAC programming and ongoing recalibration.
- Risks: high complexity and many hardware-specific branches. USB and MMIO use different RF access mechanisms. Channel computation includes center-channel/group-index math and table selection with little validation. TSSI and temperature paths are numerically delicate and packed with fixed-point constants.
- Study notes: separate concerns when studying: low-level RF access, static-table application, channel programming, tx-power/TSSI math, and delayed calibration work. The call graph from `mt76x0_set_channel` is a good entry point.
