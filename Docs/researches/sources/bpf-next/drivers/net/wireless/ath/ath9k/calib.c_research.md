# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/calib.c

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/calib.c`
Contains common calibration logic centered on noise-floor handling: median-history filtering, loading NF into hardware, retrieving/calibrating NF readings, and forcing recalibration when beacon-stuck interference is suspected. Key functions are `ath9k_hw_loadnf`, `ath9k_hw_getnf`, `ath9k_hw_start_nfcal`, `ath9k_hw_bstuck_nfcal`, `ath9k_hw_reset_calvalid`, and helpers around `ath9k_nfcal_hist`; `NFCAL_PENDING`/`NFCAL_INTF` flags alter behavior under interference. It depends on EEPROM ops, register RMW buffering, channel limits from `ah->nf_2g`/`nf_5g`, and reset/beacon recovery code; integration-wise it feeds `chan->noisefloor` and `ah->noise`, which higher layers use for RSSI/spectral behavior. Risks are long polling timeouts, chainmask/HT40 handling, median history masking transient faults, and the deliberate bypass of NF caps during interference recovery.
