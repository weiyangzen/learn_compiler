# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/eeprom.h

Source group: `group-002747-9acc4111092e`
Grouped report: `Docs/researches/groups/group-002747-9acc4111092e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/eeprom.h`
- Purpose: defines EEPROM layout constants, version gates, packed-field extract macros, calibration sizes, and the core in-memory structs used by `eeprom.c`.
- Important symbols: offset/version macros like `AR5K_EEPROM_VERSION_*`, `AR5K_EEPROM_MODES_*`, `AR5K_EEPROM_GROUP*`, `AR5K_EEPROM_TARGET_PWRSTART`, read helpers `AR5K_EEPROM_READ` and `AR5K_EEPROM_READ_HDR`, and structs `ath5k_eeprom_info`, `ath5k_chan_pcal_info*`, `ath5k_pdgain_info`, `ath5k_rate_pcal_info`, `ath5k_edge_power`.
- Configuration content: this header encodes the ABI between raw EEPROM storage and the parser. It documents per-version format shifts, per-mode counts, calibration-point counts, CTL/spur layout, and mode enums used throughout ath5k.
- Dependencies: assumes `ath5k_hw_nvram_read` exists, uses kernel scalar types and boolean fields, and is consumed directly by EEPROM parsing and any later code reading `cap_eeprom`.
- Integration role: this is the schema for ath5k EEPROM handling. The macros determine every offset and bitfield extraction; the structs hold the fully decoded calibration state for radio init and txpower logic.
- Risks: several comments acknowledge uncertain or historical quirks, for example `AR5K_EEPROM_VERSION_4_7` being `0x3007` with “4007 ?”, mixed old/new field semantics, and different `ee_x_gain` interpretations across EEMAP versions. Any downstream consumer must honor those distinctions.
- Study notes: read this alongside `eeprom.c`; most of the complexity lives in versioned offsets and curve-size constants. The comments in `struct ath5k_eeprom_info` are unusually valuable because they explain semantic meaning, not just storage layout.
