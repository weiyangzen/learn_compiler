# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/eeprom.c

Source group: `group-002747-9acc4111092e`
Grouped report: `Docs/researches/groups/group-002747-9acc4111092e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/eeprom.c`
- Purpose: parses EEPROM/NVRAM calibration and capability data into `ah->ah_capabilities.cap_eeprom`, including headers, per-mode RF settings, power-calibration curves, regulatory edge limits, and spur-channel data.
- Important symbols: `ath5k_eeprom_init`, `ath5k_eeprom_detach`, `ath5k_eeprom_mode_from_channel`, plus major helpers `ath5k_eeprom_init_header`, `ath5k_eeprom_init_modes`, `ath5k_eeprom_read_pcal_info`, `ath5k_eeprom_read_ctl_info`, `ath5k_eeprom_read_spur_chans`, and the three calibration readers/converters for RF5111/RF5112/RF2413 EEPROM maps.
- Configuration logic is heavily version- and map-dependent: EEPROM version gates offsets, field encodings, defaults, and feature presence; `AR5K_EEPROM_EEMAP(ee_misc0)` selects which calibration format parser to use; some older versions override decoded values with hardcoded defaults.
- Dependencies: `ath5k.h` hardware state, `eeprom.h` offset/field macros and data structures, `reg.h` bit helpers, and kernel allocation (`kcalloc`, `kfree`, `kzalloc_objs`). Reads are abstracted through `AR5K_EEPROM_READ*`, which depend on bus-specific NVRAM access.
- Integration role: this file produces the calibration dataset consumed later by reset/init/radio/txpower code. It also populates EEPROM-derived capabilities like rfkill GPIO polarity, serdes presence, turbo power, target rate powers, and antenna switch tables.
- Risks: many parsers unpack tightly packed bitfields with version-specific layouts, so off-by-one/offset mistakes would silently corrupt RF calibration; checksum validation has a “fail safe” size cap but still trusts many EEPROM contents; dynamic `pd_curves` allocation requires `ath5k_eeprom_detach` cleanup; older malformed EEPROMs are explicitly expected.
- Study notes: track the conversion pipeline from raw packed EEPROM words to generic `pd_curves`; `ath5k_eeprom_bin2freq` and section-offset calculations are central to understanding all mode-specific data; note that 2413 calibration sections are variable-layout and depend on supported modes.
