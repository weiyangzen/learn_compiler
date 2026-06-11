# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/reg_aic.h

Source group: `group-002764-61ce7ce21b00`
Grouped report: `Docs/researches/groups/group-002764-61ce7ce21b00_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/reg_aic.h`
Purpose: register definitions for AIC, the Bluetooth/WLAN antenna interference-cancellation path on AR9003-era PHY blocks. Important symbols: per-chain control/status/SRAM registers (`AR_PHY_AIC_CTRL_*`, `AR_PHY_AIC_STAT_*`, `AR_PHY_AIC_SRAM_*`) and dense field masks for calibration, monitor state, attenuation, RSSI thresholds, and SRAM programming. Dependencies/integration: relies on `AR_SM_BASE`, `AR_SM1_BASE`, and `AR_AGC_BASE` from other PHY headers; used by coexistence/calibration code rather than generic TX/RX. Risks/study notes: fields are packed and chain-specific, so confusion between B0/B1 or control vs status words would silently corrupt AIC tuning rather than fail loudly.
