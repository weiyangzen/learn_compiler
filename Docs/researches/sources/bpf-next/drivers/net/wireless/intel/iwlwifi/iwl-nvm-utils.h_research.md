# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-nvm-utils.h

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-nvm-utils.h`
- Purpose: defines the runtime NVM/capability container and declares helper functions to populate band/channel/HT data.
- Important symbols: `struct iwl_nvm_data` with hardware MAC, calibration placeholders, SKU flags, radio config fields, LAR/VHT160 state, per-band `supported_band`, per-band iftype data cache, and flexible `channels[]`.
- Dependencies: cfg80211/mac80211 types and `iwl_trans`.
- Integration role: core data object passed from parsing to the rest of the driver; capability builders in `iwl-nvm-parse.c` mutate this structure in place.
- Risks/study notes: flexible-array allocation size must match channel-table variant chosen by parser; capability booleans are post-policy values, not raw NVM bits.
