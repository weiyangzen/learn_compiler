# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/eeprom.h

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/eeprom.h`
Purpose: MT7603 EEPROM layout/constants. It enumerates byte offsets for MAC, NIC config, RSSI offsets, power tables, calibration fields, and defines bit masks for RX/TX path count fields.

Integration role: used by `eeprom.c`, `init.c`, and `mcu.c` to interpret raw EEPROM bytes and build MCU configuration payloads. Study note: offsets are a hard ABI with firmware/hardware; `MT_TX_POWER_GROUP_SIZE_5G`/`GROUPS_5G` indicate structured but not fully decoded 5 GHz tables.
