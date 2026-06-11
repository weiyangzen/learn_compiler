# Research: sources/bpf-next/net/mac80211/tests/chan-mode.c

Source group: `group-004095-e6e40f6cebb1`
Grouped report: `Docs/researches/groups/group-004095-e6e40f6cebb1_research.md`

## `sources/bpf-next/net/mac80211/tests/chan-mode.c`
- Purpose: parameterized KUnit coverage for `ieee80211_determine_chan_mode()`, especially downgrade/error behavior across HT/VHT/HE/EHT capability mismatches and bandwidth constraints.
- Important symbols/configuration: `determine_chan_mode_cases[]` encodes scenario-driven expectations, including strict-mode behavior, BSS membership selectors, VHT/HE basic MCS requirements, EHT puncturing, and expected `conn.mode` / `conn.bw_limit`; `test_determine_chan_mode()` builds synthetic BSS IEs and asserts either an error or downgraded connection mode.
- Dependencies/integration: uses the test harness from `util.h` (`T_SDATA(test)`), fake `cfg80211_bss` IE blobs, and directly toggles hardware flags like `IEEE80211_HW_DISALLOW_PUNCTURING` and `IEEE80211_HW_STRICT`.
- Risks: this test depends on hand-authored IE byte arrays, so future IE format or capability interpretation changes can make failures hard to diagnose. It also intentionally checks downgrade semantics, so behavior changes may be valid but will require careful expectation updates.
- Study notes: this is a high-signal spec for connection-mode negotiation policy. The case table documents what mac80211 treats as fatal, what it downgrades, and how userspace-provided selectors alter validation.
