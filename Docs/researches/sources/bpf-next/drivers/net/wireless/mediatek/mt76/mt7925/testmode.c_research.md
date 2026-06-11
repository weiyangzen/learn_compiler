# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/testmode.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/testmode.c`
Purpose: driver-private testmode command/query plumbing over nl80211/mac80211 testmode.

Important symbols/configuration: defines MT7925-specific nested attributes, fixed response size `MT7925_EVT_RSP_LEN`, `mt7925_tm_set()` for mode switching and raw MCU command send, and `mt7925_tm_query()` for synchronous query/response extraction.

Dependencies/integration: depends on generic mt76 testmode enable/state checks, firmware testmode command structs from `mcu.h`, and monitor-mode gating in mac80211.

Risks/study notes: the code copies raw request structs directly into firmware command buffers and inspects `req->padding` as a command selector, so ABI expectations are rigid. Testmode forces PM off when entering test mode; failure paths could leave PM/test state mismatched if extended later.
