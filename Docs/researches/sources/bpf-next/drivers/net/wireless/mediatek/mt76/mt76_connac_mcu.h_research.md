# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac_mcu.h

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac_mcu.h`
- Purpose: central MCU ABI header for ConnAC-family drivers. It defines command/event IDs, TLV tags, packed wire structs, bitfields, helper macros, and prototypes used by `mt76_connac_mcu.c` and consuming drivers.
- Important symbols: command construction macros `MCU_CMD`, `MCU_EXT_CMD`, `MCU_UNI_CMD`, `MCU_CE_CMD`; descriptor structs `mt76_connac2_mcu_txd`, `mt76_connac2_mcu_uni_txd`, `mt76_connac2_mcu_rxd`; STA/WTBL/BSS TLVs; firmware/patch trailer structs; phy mode and HE capability bit definitions.
- Dependencies: `mt76_connac.h` plus core kernel bitfield/endian/mac80211 types. The header assumes exact hardware ABI packing via `__packed` and alignment annotations.
- Integration role: establishes the binary contract for host<->firmware communication and provides reusable allocation/helpers like `mt76_connac_mcu_alloc_sta_req`, `mt76_connac_mcu_get_wlan_idx`, and cipher/download-mode translation.
- Risks: ABI fragility is high. Many enums and tag values are firmware-facing; changing field order/size breaks runtime. Size macros such as `MT76_CONNAC_STA_UPDATE_MAX_SIZE` encode buffer assumptions that callers depend on.
- Study notes: use this as the lookup table while reading the `.c` file. The command macros and TLV structs explain most of the “magic numbers” emitted by helper functions.
