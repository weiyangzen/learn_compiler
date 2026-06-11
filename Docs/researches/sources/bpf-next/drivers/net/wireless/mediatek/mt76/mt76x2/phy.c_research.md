# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/phy.c

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/phy.c`
Purpose: MT76x2 PHY-side gain, TX power, TX delay, TSSI compensation, and per-channel AGC adjustment logic for the shared `mt76x02_dev`.

Important symbols/configuration: `mt76x2_apply_gain_adj()` applies EEPROM/MCU-derived high-gain offsets; `mt76x2_phy_set_txpower_regs()` programs PA/TX ALC/RF gain registers by band and external PA presence; `mt76x2_phy_set_txpower()` computes per-chain/base power from `mt76x2_get_power_info()`, rate-power tables, bandwidth deltas, and clamps chain gain to `0x2f`; `mt76x2_phy_tssi_compensate()` runs a two-phase MCU TSSI flow and optional DPD calibration; `mt76x2_phy_update_channel_gain()` dynamically changes AGC/RXO thresholds based on averaged RSSI and channel width.

Dependencies: heavily uses `mt76_rr/wr/rmw[_field]`, EEPROM/calibration state in `dev->cal`, rate-power helpers from `mt76x02_phy`, MCU commands (`mt76x2_mcu_tssi_comp`, `mt76x02_mcu_calibrate`), and mac80211 channel/band/width enums.

Integration role: this is the runtime PHY tuning layer called after channel changes and during periodic calibration, bridging static EEPROM power data with live temperature/RSSI/bandwidth behavior.

Risks: many magic register values are band/PA-specific; `target_power_delta[1]` is computed against `chain[0].target_power`, which is unusual and worth double-checking; AGC/radar handling is register-order sensitive; TSSI/DPD path depends on calibration flags and may silently skip work.

Study notes: follow the sequence `get_power_info -> get_rate_power -> limit -> compute base_power/txp_0/txp_1 -> program txpower`; the low-gain path pivots mainly on RSSI thresholds plus width/band/ext-LNA conditions.
