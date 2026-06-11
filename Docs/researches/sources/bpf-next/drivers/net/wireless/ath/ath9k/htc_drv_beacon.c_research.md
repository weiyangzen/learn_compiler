# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_beacon.c

Source group: `group-002761-b5a0196ee9af`
Grouped report: `Docs/researches/groups/group-002761-b5a0196ee9af_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_beacon.c`
- Purpose: HTC-mode beacon scheduling and transmission, including beacon queue setup, SWBA handling, per-slot multi-VIF beaconing, buffered broadcast delivery, and CSA completion.
- Important symbols: `ath9k_htc_beaconq_config`; mode-specific config helpers `*_sta`, `*_ap`, `*_adhoc`; transmit helpers `ath9k_htc_send_buffered`, `ath9k_htc_send_beacon`; slot logic `ath9k_htc_choose_bslot`, `ath9k_htc_assign_bslot`, `ath9k_htc_remove_bslot`, `ath9k_htc_set_tsfadjust`; top-level `ath9k_htc_swba`.
- Dependencies: `htc.h`, mac80211 beacon/buffered-broadcast helpers, WMI interrupt commands, ath common beacon config helpers, HTC TX path.
- Integration role: translates firmware SWBA events and mac80211 beacon state into actual HTC beacon/CAB transmissions for up to `ATH9K_HTC_MAX_BCN_VIF` interfaces.
- Risks: slot-based multi-beacon logic assumes shared beacon interval constraints; CAB send path drops frames if headroom/slots are insufficient. Beacon-stuck detection triggers fatal reset after repeated pending beacons.
- Study notes: `tsfadjust` is precomputed per slot and written into beacon timestamps before transmit.
