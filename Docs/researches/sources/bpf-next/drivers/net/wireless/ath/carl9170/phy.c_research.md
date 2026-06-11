# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/phy.c

Source group: `group-002765-ef76bcabe055`
Grouped report: `Docs/researches/groups/group-002765-ef76bcabe055_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/phy.c`
- Purpose: PHY/RF initialization, channel switching, calibration-data application, TX power derivation, and noise-floor collection.
- The file contains major hardware bring-up tables: `ar5416_phy_init[]`, `carl9170_rf_initval[]`, and `carl9170_phy_freq_params[]`. These encode register presets and per-channel delta-slope coefficients for HT/non-HT channel programming.
- `carl9170_init_phy()`, `carl9170_init_phy_from_eeprom()`, `carl9170_init_rf_banks_0_7()`, and `carl9170_init_rf_bank4_pwr()` translate EEPROM modal data plus channel/bandwidth into concrete PHY/RF register writes.
- Calibration and power logic is substantial. `carl9170_set_freq_cal_data()` interpolates VPD/power pier data; `carl9170_set_power_cal()` interpolates target powers; `carl9170_calc_ctl()` applies regulatory/CTL edge caps and computes `heavy_clip`.
- `carl9170_set_channel()` is the integration hotspot. It resets BB/ADDA, programs PHY/RF tables, triggers `CARL9170_CMD_FREQ_START` and `CARL9170_CMD_RF_INIT`, writes turbo/HT state, loads calibration/power data, sets MAC TPC, and retries/restarts on PHY init failure.
- Risks: this is table-driven low-level code with many magic constants and tight coupling to EEPROM contents. Recursive retry inside `carl9170_set_channel()` is bounded indirectly by `chan_fail`; repeated failures escalate to full device restart.
