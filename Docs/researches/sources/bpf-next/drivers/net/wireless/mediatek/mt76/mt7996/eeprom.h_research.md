# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/eeprom.h

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/eeprom.h`
Purpose: MT7996 EEPROM field definitions and small helpers.

Important symbols/configuration: EEPROM offsets for chip/version/MAC/Wi-Fi config/rate deltas/target powers; bitfields for per-band path/rx-path/NSS/band-select/FEM config; helper functions for 5 GHz and 6 GHz channel-group indexing.

Dependencies/integration: consumed by `eeprom.c` and any power/channel code needing field decoding.

Risks/study notes: offset/bitfield correctness is central because higher-level capability parsing is purely table-driven from these macros.
