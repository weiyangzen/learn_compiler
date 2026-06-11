# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/pcu.c

Source group: `group-002747-9acc4111092e`
Grouped report: `Docs/researches/groups/group-002747-9acc4111092e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/pcu.c`
- Purpose: implements Protocol Control Unit behavior around frame timing, station/BSSID/multicast filtering, TSF and beacon timer control, MIB counter harvesting, opmode setup, and RX PCU enable/disable.
- Important symbols: `ath5k_hw_get_frame_duration`, `ath5k_hw_get_default_{slottime,sifs}`, `ath5k_hw_update_mib_counters`, `ath5k_hw_set_lladdr`, `ath5k_hw_set_bssid`, `ath5k_hw_set_bssid_mask`, `ath5k_hw_{get,set}_rx_filter`, `ath5k_hw_{get,set,reset}_tsf*`, `ath5k_hw_init_beacon_timers`, `ath5k_hw_check_beacon_timers`, `ath5k_hw_set_coverage_class`, `ath5k_hw_set_opmode`, `ath5k_hw_pcu_init`.
- Configuration behavior: timing calculations adapt to bandwidth modes (`default`, `40MHz`, `10MHz`, `5MHz`); ACK duration table programming for AR5212 can use either base-rate ACKs or `ack_rates_high`; opmode configuration differs across station/AP/IBSS/monitor and has AR5210-specific control-bit handling.
- Dependencies: uses mac80211 rate/channel definitions, unaligned access helpers, ath-common shared state (`macaddr`, `curbssid`, `curaid`, `bssidmask`), and numerous register macros from `reg.h`.
- Integration role: this is the central PCU programming layer used by reset/config/beacon/mac80211 paths. It translates driver mode and association state into concrete PCU registers and timer state.
- Risks: TSF reads require retry logic to avoid torn upper/lower values; beacon timers can drift badly in IBSS after TSF jumps, and the file carries explicit validation/workaround logic; RX filter programming has hardware quirks, including AR5210 using promiscuous mode to surface radar events; coverage-class changes must keep slot/SIFS/ACK/CTS timing coherent.
- Study notes: the most instructive pieces are the timing model and beacon-timer commentary. The long explanation around `ath5k_hw_check_beacon_timers` captures real hardware behavior and why higher-level IBSS bugs can emerge from timer skew.
