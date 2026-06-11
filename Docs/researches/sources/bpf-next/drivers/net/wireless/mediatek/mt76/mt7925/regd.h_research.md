# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/regd.h

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/regd.h`
Purpose: public declarations for MT7925 regulatory helpers.

Important symbols/configuration: exposes update, notifier, init, country-change, BE-control, and CLC support functions.

Dependencies/integration: includes `mt7925.h`, so consumers get full device/type visibility. Used by probe/init/resume and regulatory callback setup code elsewhere.

Risks/study notes: minimal header; the key point is that regulatory state is treated as an MT7925-specific subsystem, not purely generic `mt792x`.
