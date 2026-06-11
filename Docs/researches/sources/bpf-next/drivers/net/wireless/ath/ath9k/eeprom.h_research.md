# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom.h

Source group: `group-002761-b5a0196ee9af`
Grouped report: `Docs/researches/groups/group-002761-b5a0196ee9af_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/eeprom.h`
- Purpose: master EEPROM ABI/header for ath9k: constants, packed on-flash/on-NVRAM layouts, enum keys, and the `eeprom_ops` backend vtable.
- Important symbols: EEPROM magic/version constants; band/power/calibration size constants; packed structs `base_eep_header`, `modal_eep_header`, `ar5416_eeprom_def`, `ar5416_eeprom_4k`, `ar9287_eeprom`; `enum eeprom_param`; `struct eeprom_ops`.
- Dependencies: includes `../ath.h`, `cfg80211`, and `ar9003_eeprom.h`; all layouts are kernel-endian aware via `__le16/__le32`, `__packed`, and swap macros.
- Integration role: shared contract between generic EEPROM code and chipset-specific implementations, and a binary-layout definition for raw EEPROM blobs.
- Risks: many macros assume surrounding local identifiers, e.g. `EEP_RFSILENT_GPIO_SEL` references `ah`; there is also a duplicated `extern const struct eeprom_ops eep_ar9287_ops;` declaration.
- Study notes: modal header array indexing is convention-sensitive (`IS_CHAN_2GHZ(chan)` is used directly as an index in other files), so 5 GHz vs 2 GHz ordering must be read carefully.
