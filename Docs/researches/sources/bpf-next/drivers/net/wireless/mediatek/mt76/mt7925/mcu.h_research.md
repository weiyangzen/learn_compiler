# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/mcu.h

Source group: `group-002841-86e58d019b81`
Grouped report: `Docs/researches/groups/group-002841-86e58d019b81_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/mcu.h`
- Purpose: MCU protocol definitions for MT7925: wire structs, enums, TLVs, helper macros, buffer-size constants, and public function prototypes.
- Important symbols/config: Defines `mt7925_mcu_rxd`, `mt7925_mcu_uni_event`, scan/ROC/BSS/STA TLVs, txpower and WoW payloads, `MT7925_STA_UPDATE_MAX_SIZE`, `MT7925_BSS_UPDATE_MAX_SIZE`, and `MT_CONNAC3_SKU_POWER_LIMIT`; `mt7925_mcu_get_cipher()` maps cfg80211 cipher IDs into firmware cipher enums.
- Integration/risk/study: This header is the ABI map for `mcu.c` and for any caller constructing or parsing MT7925 firmware messages. The size macros and packed struct layouts are especially important because the implementation in `mcu.c` assumes them directly.
