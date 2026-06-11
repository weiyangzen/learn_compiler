# Research: sources/bpf-next/net/mac80211/s1g.c

Source group: `group-004094-15787e03525f`
Grouped report: `Docs/researches/groups/group-004094-15787e03525f_research.md`

## `sources/bpf-next/net/mac80211/s1g.c`
- Purpose: S1G-specific helpers, mainly rate bookkeeping and TWT action handling for Sub-1 GHz stations/APs.
- Important symbols/configuration: `ieee80211_s1g_sta_rate_init()` forces S1G rate-type stats. `ieee80211_s1g_is_twt_setup()` is a small classifier. RX/TX TWT flow is split across `ieee80211_s1g_rx_twt_action()`, `ieee80211_s1g_rx_twt_setup()`, `ieee80211_s1g_rx_twt_teardown()`, and `ieee80211_s1g_status_twt_action()`. Capability translation is in `ieee80211_s1g_cap_to_sta_s1g_cap()`. `ieee80211_s1g_use_ndp_ba()` gates NDP BlockAck use from vif/hardware/peer capability state.
- Dependencies: uses management frame layouts from `<linux/ieee80211.h>`, station/link state from mac80211 internals, and driver hooks `drv_add_twt_setup()` / `drv_twt_teardown_request()`. TX helpers rely on `ieee80211_tx_skb()`.
- Integration role: complements RX action classification in `rx.c`; that file decides which S1G action frames are worth queueing, while this file performs the actual AP-side TWT response/teardown work and populates per-station S1G capability/state used elsewhere.
- Risks: the implementation explicitly does not support broadcast TWT and answers by mutating the received setup fields into a reject/disabled response; any caller assuming the skb payload remains immutable would be wrong. Capability parsing writes aggregate limits directly from a single capability bit, so incorrect IE interpretation would affect AMSDU sizing and aggregation behavior.
- Study notes: follow the TWT request lifecycle end-to-end: RX classification in `rx.c`, queueing to interface work, driver callback here, then follow-up response generation. Also note the split between management-path behavior and simple capability/stat initialization helpers.
