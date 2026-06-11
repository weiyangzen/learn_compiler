# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/mac.h

Source group: `group-002841-86e58d019b81`
Grouped report: `Docs/researches/groups/group-002841-86e58d019b81_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/mac.h`
- Purpose: Small MT7925 MAC header with WTBL layout constants and one helper.
- Important symbols/config: Defines `MT_WTBL_TXRX_CAP_RATE_OFFSET`, `MT_WTBL_TXRX_RATE_G2_HE`, `MT_WTBL_TXRX_RATE_G2`, and `MT_WTBL_AC0_CTT_OFFSET`; `mt7925_mac_wtbl_lmac_addr()` selects the WTBL group via `MT_WTBLON_TOP_WDUCR` and returns the LMAC offset.
- Integration/risk/study: The helper has a side effect before returning an address, so callers implicitly program WTBL window state on every lookup.
