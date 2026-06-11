# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/mcu.h

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/mcu.h`
- Purpose: MT7921-specific MCU event/request layouts and protocol constants not shared with generic connac headers.
- Important symbols: `struct mt7921_mcu_tx_done_event`, `struct mt7921_mcu_eeprom_info`, `struct mt7921_txpwr_req/event`, `struct mt7921_wf_rf_pin_ctrl_event`, `struct mt7921_clc_info_tlv`, and enums for ext events and testmode.
- Dependencies: shared `mt76_connac_mcu.h`, packed LE layout expectations, and structures consumed in `mcu.c`, `debugfs.c`, and testmode code.
- Integration role: protocol ABI definitions for firmware event parsing and request payload building.
- Risks: binary compatibility is implicit; bad sizes or field interpretations would corrupt event parsing rather than fail loudly.
- Study notes: use alongside `mcu.c`; every custom event parser there maps back to a struct here.
