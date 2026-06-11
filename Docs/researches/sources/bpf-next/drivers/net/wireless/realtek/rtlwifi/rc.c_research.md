# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rc.c

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rc.c`
- Purpose: rtlwifi’s mac80211 rate-control module, mostly selecting optimistic top rates and triggering AMPDU aggregation.
- Important symbols/configuration: `_rtl_rc_get_highest_rix()` computes a single top rate from mode/band/NSS/VHT bandwidth; `_rtl_rc_rate_set_series()` fills `ieee80211_tx_rate`; `rtl_get_rate()` populates up to four retry stages; `_rtl_tx_aggr_check()` and `rtl_tx_status()` decide when to start BA sessions; `rtl_rate_ops` registers as `"rtl_rc"`.
- Dependencies: mac80211 rate-control API, `rtl_sta_info` wireless-mode state from association/STA-add paths, RF type from PHY, and special-data detection from base/core code.
- Integration role: supplies a lightweight driver-local RC backend rather than relying on a more advanced external algorithm.
- Risks: logic is intentionally simplistic and firmware-centric; comments state the chosen rate is often informational rather than the real hardware rate; aggregation start depends on traffic heuristics and may be fragile around scanning/link transitions.
- Study notes: the important coupling is with `sta_entry->wireless_mode`, which is populated elsewhere (`core.c`).
