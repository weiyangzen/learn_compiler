# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mcu.h

Source group: `group-002839-9679b648fb32`
Grouped report: `Docs/researches/groups/group-002839-9679b648fb32_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mcu.h`
Purpose: packed firmware ABI definition header for the MT7915 MCU interface. It provides command enums, event/notification structs, BSS/station TLV payload layouts, txpower/rate/thermal/SER constants, and serialization size limits used by `mcu.c`.

Important symbols/configuration: `struct mt7915_mcu_thermal_ctrl`, `struct mt7915_mcu_rdd_report`, `struct mt7915_mcu_background_chain_ctrl`, `struct mt7915_mcu_tx`, `struct mt7915_mcu_muru_stats`, and the `bss_info_*` structs define on-wire layouts. Important enums include firmware log selectors, TWT agreement commands, WA parameter commands, MMPS modes, rate parameter selectors, txpower feature IDs, SPR actions, thermal control IDs, BF/MURU/SER commands, and beacon sub-TLV tags. Buffer sizing is guarded by `MT7915_MAX_BEACON_SIZE`, `MT7915_MAX_BSS_OFFLOAD_SIZE`, and `MT7915_BSS_UPDATE_MAX_SIZE`.

Dependencies: includes `../mt76_connac_mcu.h` and relies on shared macros/types from `mt7915.h` such as `MT7915_SKU_RATE_NUM`, `IEEE80211_NUM_ACS`, and `MT_TXD_SIZE`.

Integration role: this header is the MCU contract shared across compile units. `mcu.c` uses it to build/parse messages; `main.c` indirectly depends on these layouts through calls into `mcu.c`. Because most structs are `__packed`, this file is ABI-critical rather than just descriptive.

Risks and study notes: these layouts are brittle by design. Any field reorder, alignment change, or size-macro drift can silently break firmware interop. The size macros are especially important because allocation in `mcu.c` assumes they cover the maximum serialized TLV set; adding a new TLV requires auditing these constants. This file is best studied alongside the matching builder/parsing functions in `mcu.c`.
