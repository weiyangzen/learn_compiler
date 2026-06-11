# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/mcu.h

Source group: `group-002844-ae85cbdc5cf0`
Grouped report: `Docs/researches/groups/group-002844-ae85cbdc5cf0_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/mcu.h`
- Purpose: firmware ABI header for the MT7996 MCU path. It defines RX descriptors/events, request TLVs, rate/beamforming/thermal/eeprom payloads, command tags, and request size caps used by `mcu.c`.
- Important symbols/configuration: `struct mt7996_mcu_rxd` is the common event header; `struct mt7996_mcu_uni_event` carries UNI command status; thermal, countdown, radar, EEPROM, MIB, RRO, BSS, STA, header-translation, beamforming, fixed-rate, and TWT payload structs describe on-wire packed formats.
- Dependencies: extends `../mt76_connac_mcu.h`, so many TLV tags referenced from `mcu.c` come from the generic connac layer while this file provides MT7996-specific additions. Visible fields are strongly endian-annotated (`__le16`, `__le32`, `__le64`) and mostly `__packed`.
- Integration role: `mcu.c` allocates SKBs sized with `MT7996_BSS_UPDATE_MAX_SIZE`, `MT7996_STA_UPDATE_MAX_SIZE`, `MT7996_BEACON_UPDATE_SIZE`, then fills these structs directly before `mt76_mcu_skb_send_msg()`. Event handlers cast incoming SKB data to these types.
- Risks: this file is effectively binary protocol documentation. Any struct padding drift, wrong `len` interpretation, or tag mismatch breaks firmware interaction. Size macros encode assumptions about maximum TLV combinations and MLD link count (`sizeof(struct mld_setup_link) * 3`), so future feature growth can silently overflow if not updated.
- Study notes: use this as the lookup table when reading `mcu.c`. The enums near the bottom group UNI subcommands by subsystem (`SR`, `THERMAL`, `RRO`, `SER`, `SDO`, `TXPOWER`, etc.), which helps map host calls to firmware domains.
