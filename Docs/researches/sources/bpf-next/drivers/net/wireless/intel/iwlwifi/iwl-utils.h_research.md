# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-utils.h

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-utils.h`
- Purpose: declarations for shared utility helpers plus a small IE-offset finder.
- Important symbols: `iwl_tx_tso_segment()` with `CONFIG_INET` stub fallback, `iwl_find_ie_offset()`, `iwl_average_neg_dbm()`.
- Dependencies: cfg80211, 802.11 management frame layout, and skbuff/netdev types.
- Integration role: lightweight include for consumers needing TX segmentation, beacon IE parsing, or signal averaging.
- Risks/study notes: the no-`CONFIG_INET` stub deliberately warns and returns `-1`; `iwl_find_ie_offset()` returns `0` on failure, which overlaps a valid frame-start offset in principle, so callers must understand that it is intended for beacon variable fields only.
