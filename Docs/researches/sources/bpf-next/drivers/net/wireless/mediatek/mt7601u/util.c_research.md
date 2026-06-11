# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/util.c

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/util.c`
- Purpose: add/remove 2-byte header padding required when 802.11 header length is not 4-byte aligned.
- Important symbols: `mt76_remove_hdr_pad()` and `mt76_insert_hdr_pad()`.
- Integration role: used by TX status completion and TX preparation so DMA-visible packet layout matches hardware expectations while mac80211-visible SKBs stay normal.
- Risks: direct `memmove()` over skb data assumes enough writable headroom after `skb_cow()`; small but ABI-relevant packet-format helper.
