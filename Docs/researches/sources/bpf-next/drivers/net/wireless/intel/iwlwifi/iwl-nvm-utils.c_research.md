# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-nvm-utils.c

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-nvm-utils.c`
- Purpose: smaller helpers for band/channel slicing and HT capability construction reused by the main NVM parser.
- Important symbols: `iwl_init_sband_channels()` and `iwl_init_ht_hw_capab()`.
- Dependencies: `iwl_nvm_data`, cfg80211/mac80211 HT caps, module params, transport configuration (`rx_with_siso_diversity`, `ht_params`).
- Integration role: isolates repeatable low-level capability assembly so `iwl-nvm-parse.c` can focus on source parsing and per-band orchestration.
- Risks/study notes: `iwl_init_sband_channels()` assumes channels are already ordered by band inside `data->channels`; HT capability logic folds together firmware/NVM capability, module policy, and RF chain count, so testing should vary all three axes.
