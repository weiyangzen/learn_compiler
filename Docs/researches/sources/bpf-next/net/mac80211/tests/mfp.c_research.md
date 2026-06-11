# Research: sources/bpf-next/net/mac80211/tests/mfp.c

Source group: `group-004095-e6e40f6cebb1`
Grouped report: `Docs/researches/groups/group-004095-e6e40f6cebb1_research.md`

## `sources/bpf-next/net/mac80211/tests/mfp.c`
- Purpose: KUnit matrix for management frame protection acceptance/drop policy in `ieee80211_drop_unencrypted_mgmt()`.
- Important symbols/configuration: `accept_mfp_cases[]` spans public actions, protected-dual actions, deauth/disassoc exceptions, robust action frames, association state, unicast/multicast, decrypted state, and MFP-enabled STA flags; `accept_mfp()` synthesizes skb headers and checks the returned `ieee80211_rx_result`.
- Dependencies/integration: pulls internal headers `ieee80211_i.h` and `sta_info.h`, uses `set_sta_flag()` and direct `sta._flags` manipulation to model peer state, and uses KUnit skb helpers.
- Risks: static `struct sta_info sta` is reset manually, so the test only covers the specific fields needed by the drop logic. Because results are exact enum values, any policy change will surface here immediately.
- Study notes: the case table doubles as executable documentation for MFP policy, especially the distinction between public vs protected-dual frames and the special allowance for deauth/disassoc before keys exist.
