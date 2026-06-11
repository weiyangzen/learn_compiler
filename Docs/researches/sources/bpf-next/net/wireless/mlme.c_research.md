# Research: sources/bpf-next/net/wireless/mlme.c

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/wireless/mlme.c`
- Purpose: cfg80211 MLME plumbing for auth/assoc/deauth/disassoc, management frame registration/dispatch, MIC failure notifications, DFS CAC/radar events, and some MLO-specific validation.
- Important symbols: receive/transmit handlers (`cfg80211_rx_assoc_resp`, `cfg80211_rx_mlme_mgmt`, `cfg80211_tx_mlme_mgmt`), userspace MLME ops (`cfg80211_mlme_auth/assoc/deauth/disassoc/mgmt_tx`), registration machinery (`cfg80211_mlme_register_mgmt`, `cfg80211_rx_mgmt_ext`), DFS/CAC workers, and MLO helpers (`cfg80211_mlme_check_mlo*`, `cfg80211_mlo_reconf_add_done`).
- Dependencies: nl80211 event senders, SME helpers, BSS refcount helpers, driver ops via `rdev_*`, management frame capability masks, cfg80211 workqueue, regulatory/DFS helpers, and optional WEXT MIC failure events.
- Integration role: this is the main bridge between driver-reported MLME events, cfg80211 internal connection state, and userspace notifications; it also owns management-frame subscription matching and radar/CAC event propagation.
- Risks: connection/MLO paths have heavy reference-management requirements for per-link BSS objects. Mgmt registration matching is prefix-based on frame body data and protected by spinlock/RCU-sensitive update flow. DFS/CAC logic is asynchronous and tied to channel state mutation.
- Study notes: there are three distinct concerns interleaved here: connection state machine glue, userspace mgmt frame API, and DFS/radar event handling. The MLO compatibility checks validate ML element consistency across requested links before association.
