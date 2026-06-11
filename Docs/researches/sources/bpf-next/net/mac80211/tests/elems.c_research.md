# Research: sources/bpf-next/net/mac80211/tests/elems.c

Source group: `group-004095-e6e40f6cebb1`
Grouped report: `Docs/researches/groups/group-004095-e6e40f6cebb1_research.md`

## `sources/bpf-next/net/mac80211/tests/elems.c`
- Purpose: KUnit regression test for element defragmentation/parsing of fragmented EHT Multi-Link Elements and nested per-STA profiles.
- Important symbols/configuration: `mle_defrag()` builds a synthetic skb containing a fragmented MLE plus fragmented STA profile using `ieee80211_fragment_element()`, then parses with `ieee802_11_parse_elems_full()` and checks `ml_basic`, `ml_basic_len`, `prof`, and `sta_prof_len`.
- Dependencies/integration: uses internal parser declarations from `../ieee80211_i.h` and depends on the parser understanding extension-element fragmentation semantics.
- Risks: the test asserts exact reconstructed lengths, so parser refactors that preserve meaning but change normalization may require updates. It also allocates/pads a raw skb and writes bytes manually, which is precise but brittle.
- Study notes: useful for understanding how mac80211 expects fragmented MLE and per-STA-profile payloads to be reassembled before higher-level ML parsing.
