# Research: sources/bpf-next/net/wireless/sme.c

Source group: `group-004156-e15b43faea1e`
Grouped report: `Docs/researches/groups/group-004156-e15b43faea1e_research.md`

## `sources/bpf-next/net/wireless/sme.c`
- Purpose: software SME for station/P2P-client connect, auth, assoc, roam, disconnect, and event delivery when drivers do not implement full `connect`/`disconnect`.
- Important symbols/config: `struct cfg80211_conn` state machine (`CFG80211_CONN_*`), `cfg80211_conn_scan()`, `cfg80211_conn_do_work()`, `cfg80211_sme_connect()/disconnect()`, `__cfg80211_connect_result()`, `cfg80211_connect_done()`, `__cfg80211_roamed()`, `cfg80211_disconnected()`, and `cfg80211_autodisconnect_wk()`.
- Dependencies/integration: consumes scan results via `cfg80211_get_bss()`, drives MLME auth/assoc/deauth helpers, publishes userspace events through `nl80211` and optional WEXT, and manages per-`wireless_dev` BSS references across links.
- Risks/study notes: state transitions are workqueue-driven and easy to race conceptually with scan completion, auth/assoc timeouts, and driver-provided connect results. Ownership rules are subtle: many APIs “consume” BSS references/events, and multi-link success/failure handling mutates `valid_links` and held BSS state.
