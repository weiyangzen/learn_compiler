# Research: sources/bpf-next/net/mac80211/tests/s1g_tim.c

Source group: `group-004095-e6e40f6cebb1`
Grouped report: `Docs/researches/groups/group-004095-e6e40f6cebb1_research.md`

## `sources/bpf-next/net/mac80211/tests/s1g_tim.c`
- Purpose: KUnit coverage for S1G TIM partial virtual bitmap decoding across block, single-AID, and OLB encodings, including inverse mode.
- Important symbols/configuration: helper macros/functions (`BC`, `pvb_add_block_bitmap()`, `pvb_add_single_aid()`, `pvb_add_olb()`) construct synthetic TIM payloads; `check_all_aids()` exhaustively validates `ieee80211_s1g_check_tim()` for AIDs 1..128; six test cases mirror Annex L-style examples.
- Dependencies/integration: exercises the public TIM decoder in `<linux/ieee80211.h>` style data structures without needing broader mac80211 context. Uses bitmap helpers heavily for expected-set construction.
- Risks: the test is byte-level and encoding-specific, so any future support for optional ADE mode or alternative parsing paths would need separate coverage. `dump_tim_bits()` is diagnostic-only but adds useful failure context.
- Study notes: this file is a compact reference for S1G TIM encoding shapes and inverse semantics. The helpers make it easy to map encoded octets back to expected AID sets.
