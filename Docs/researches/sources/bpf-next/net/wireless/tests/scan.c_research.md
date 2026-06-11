# Research: sources/bpf-next/net/wireless/tests/scan.c

Source group: `group-004156-e15b43faea1e`
Grouped report: `Docs/researches/groups/group-004156-e15b43faea1e_research.md`

## `sources/bpf-next/net/wireless/tests/scan.c`
- Purpose: KUnit coverage for scan/BSS helpers, especially IE inheritance/generation, inform-BSS ingestion, ML STA profile expansion, and 6 GHz colocated-AP parsing.
- Important symbols/config: `gen_new_ie_cases`, `test_gen_new_ie[_malformed]`, `inform_bss_inc_counter()`, `test_inform_bss_ssid_only()`, parameterized `test_inform_bss_ml_sta()`, and `test_cfg80211_parse_colocated_ap()`. It uses `../../mac80211/ieee80211_i.h` helpers to build fragmented ML elements.
- Dependencies/integration: relies on the local wiphy fixture (`T_WIPHY`), cfg80211 exported KUnit helpers, skb builders, and direct visibility into cfg80211 scan internals.
- Risks/study notes: this is the best map for understanding `cfg80211_gen_new_ie()`, ML/RNR-derived BSS creation, and colocated AP parsing rules. Coverage is scenario-driven and validates output structure more than lifetime/locking behavior.
