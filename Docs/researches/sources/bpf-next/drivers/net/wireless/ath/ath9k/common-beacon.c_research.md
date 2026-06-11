# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/common-beacon.c

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/common-beacon.c`
Provides common beacon timer calculations shared across ath9k variants: next TBTT computation plus STA, IBSS, and AP beacon-state setup. Main symbols are `ath9k_get_next_tbtt`, `ath9k_cmn_beacon_config_sta`, `ath9k_cmn_beacon_config_adhoc`, and `ath9k_cmn_beacon_config_ap`; `FUDGE`, `sw_beacon_response_time`, DTIM interval math, and BMISS threshold clamping are the main timing knobs. It depends on `ath_hw` TSF access, interrupt mask bits, and `ath_beacon_config`; ath9k-specific code in `beacon.c` calls these helpers before programming hardware. Risks are unit conversions between TU/usec, clamped BMISS/sleep durations, and the assumption that hidden association state is represented solely by `ATH_OP_PRIM_STA_VIF`.
