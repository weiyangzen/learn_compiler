# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/regd.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/regd.c`
Purpose: MT7925 regulatory/CLC handling, including country updates, 6 GHz/5.9 GHz/EHT capability masking, and notifier integration.

Important symbols/configuration: module param `disable_clc`; `mt7925_regd_clc_supported()` disables CLC on USB or via param; `mt7925_regd_be_ctrl()` toggles `dev->has_eht` based on ACPI MTCL config or firmware CLC BE-control data; `mt7925_regd_channel_update()` disables channels and adds `IEEE80211_CHAN_NO_EHT`; `mt7925_mcu_regd_update()` serializes MCU CLC/domain/SAR updates.

Dependencies/integration: depends on shared ACPI SAR helpers, wiphy/mac80211 regulatory callbacks, `mt7925_mcu_set_clc()`, `mt7925_mcu_set_channel_domain()`, and SAR programming. It bridges firmware country logic with kernel channel flags and EHT capability exposure.

Risks/study notes: `clc_chan_conf` and `has_eht` are mutated based on both ACPI and firmware-provided tables, so reasoning about final channel availability requires both sources. Suspend-aware deferral (`regd_change`) means updates may be intentionally delayed until resume.
