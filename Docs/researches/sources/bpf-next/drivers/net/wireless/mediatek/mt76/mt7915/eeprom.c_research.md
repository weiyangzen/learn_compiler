# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/eeprom.c

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/eeprom.c`
Purpose: EEPROM/efuse/default-bin loading, precal data retrieval, capability parsing, and target-power extraction for mt7915-class devices.

Important symbols/configuration: module param `enable_6ghz`; `mt7915_eeprom_load_precal()` pulls group/DPD precal blobs from MTD or nvmem when in flash mode and EEPROM flags say precal exists; `mt7915_check_eeprom()` validates chip ID against runtime silicon; `mt7915_eeprom_name()` selects the default EEPROM blob by chip and ADIE SKU; `mt7915_eeprom_load()` reads EEPROM from persistent storage or efuse blocks; `mt7915_eeprom_parse_band_config()` resolves per-band capability, including 5G/6G override and forced flash-mode when switching dual-capable EEPROMs; `mt7915_eeprom_parse_hw_cap()` computes chainmask/antenna mask and DBDC stream partitioning; txpower helpers compute per-band/chain target power and rate delta.

Dependencies: firmware API, mt76 EEPROM/of/nvmem helpers, MCU efuse read helpers, silicon/ADIE detection, and constants from `eeprom.h`.

Integration role: source of persistent hardware identity, band capability, antenna topology, calibration blobs, MAC addresses, and txpower baselines before wiphy registration.

Risks: flash/efuse/default fallback paths are subtle; enabling 6 GHz can rewrite in-memory EEPROM band-selection bits and force buffer mode; chain/path logic differs across 7915/7916/798x/7975/7976 combinations.

Study notes: the power-reading functions are worth tracing with `mt7915_tssi_enabled()` because non-TSSI hardware adds compensation bytes differently by EEPROM format version.
