# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/eeprom.c

Source group: `group-002802-4dde6172ced6`
Grouped report: `Docs/researches/groups/group-002802-4dde6172ced6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/eeprom.c`

Purpose: reads EEPROM/OTP NVM contents, verifies signatures, parses calibration/radio/SKU/channel data, and builds `iwl_nvm_data` plus cfg80211/mac80211 band/channel tables.

Important symbols/configuration:
- EEPROM/OTP addressing model: indirect address masks and link offsets (`INDIRECT_*`, `EEPROM_LINK_*`), `eeprom_indirect_address()`, `iwl_eeprom_query_addr()`, `iwl_eeprom_query16()`.
- Calibration records: `struct iwl_eeprom_calib_hdr`, `iwl_eeprom_read_calib()`.
- Regulatory/channel layout: static EEPROM band channel arrays 1..7, `struct iwl_eeprom_channel`, `enum iwl_eeprom_channel_flags`.
- Enhanced TX power parsing for newer devices: `struct iwl_eeprom_enhanced_txpwr`, `iwl_get_max_txpwr_half_dbm()`, `iwl_eeprom_enhanced_txpower()`.
- Channel map build: `iwl_init_band_reference()`, `iwl_init_channel_map()`, `iwl_mod_ht40_chan_info()`.
- Raw NVM access: semaphore helpers, signature verification, OTP init/list traversal (`iwl_eeprom_acquire_semaphore`, `iwl_eeprom_verify_signature`, `iwl_find_otp_image`, `iwl_read_eeprom`).
- Final parse entrypoint: `iwl_parse_eeprom_data()`.

Dependencies:
- Requires transport register access (`iwl_read32/write32/poll_bits`), RF config/eeprom params from `struct iwl_rf_cfg`, and helper initializers such as `iwl_init_sband_channels()` / `iwl_init_ht_hw_capab()` from external NVM utilities.
- Populates standard kernel/mac80211 types: `ieee80211_rate`, `ieee80211_channel`, `ieee80211_supported_band`.

Integration role:
- `main.c` calls `iwl_read_eeprom()` then `iwl_parse_eeprom_data()` during op-mode start.
- Output `priv->nvm_data` drives antenna masks, SKU capabilities, channel list, max TX power, temperature calibration, MAC addresses, and later family-specific config.

Risks:
- Heavy reliance on raw offsets and packed layouts; endian or bounds mistakes are easy.
- OTP traversal depends on firmware-era link-list conventions and `max_ll_items`; corruption yields partial or invalid NVM.
- `iwl_cfg80211_rates` uses `5.5 * 10`, which relies on C constant conversion to produce `55`; correct here but stylistically surprising.

Study notes:
- Follow the pipeline in order: low-level read -> signature/semaphore -> OTP/EEPROM blob -> parsed `iwl_nvm_data` -> channel/band tables.
- Distinguish “channel validity from regulatory EEPROM” from later “max TX power refinement from enhanced TXP records”.
