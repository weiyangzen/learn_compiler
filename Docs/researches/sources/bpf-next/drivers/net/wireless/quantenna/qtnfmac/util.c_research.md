# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/util.c

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/util.c`
- Purpose: small local utilities for station-list bookkeeping and chip ID stringification.
- Important symbols: `qtnf_sta_list_*` helpers and `qtnf_chipid_to_string`.
- Dependencies: list/atomic helpers, Ethernet address helpers, Quantenna chip IDs, and core types like `struct qtnf_vif`.
- Integration role: supports per-VIF station tracking and human-readable hardware identification.
- Risks: no internal locking around station-list mutation/lookup is visible here, so callers must provide serialization. `qtnf_sta_list_lookup_index` is O(n). `generation` increments on add/delete and is presumably used elsewhere for change tracking.
- Study notes: list size is maintained separately with an atomic counter, but traversals still walk the list.
