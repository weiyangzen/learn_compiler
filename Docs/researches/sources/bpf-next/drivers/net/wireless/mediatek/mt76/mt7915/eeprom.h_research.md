# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/eeprom.h

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/eeprom.h`
Purpose: EEPROM field map, calibration-size constants, band/path bitfields, rate-group metadata, and small inline helpers.

Important symbols/configuration: offsets like `MT_EE_WIFI_CONF`, `MT_EE_TX0_POWER_*`, `MT_EE_PRECAL[_V2]`; calibration sizes for different chips/ADIEs; band-select and TSSI bit masks; enums for ADIE SKU, band selection, and SKU rate groups; inline helpers `mt7915_get_channel_group_5g/6g`, `mt7915_tssi_enabled()`, `mt7915_get_cal_group_size()`, `mt7915_get_cal_dpd_size()`; exported `mt7915_sku_group_len[]`.

Dependencies: `mt7915.h`, kernel bitfield helpers, and runtime silicon/ADIE predicates.

Integration role: shared constants/inline policy used by EEPROM parsing, txpower initialization, and debugfs txpower presentation.

Risks: offsets and group calculations are hardware ABI; the 6 GHz path often returns zero or alternate sizes when unsupported, so callers must treat zero/invalid carefully.

Study notes: this header is the fastest way to understand EEPROM layout versioning between v1 and v2 hardware.
