# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-modparams.h

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-modparams.h`
- Purpose: declares global module-parameter state and helper policies derived from it for HT aggregation and A-MSDU RX sizing.
- Important symbols: `struct iwl_mod_params`, enums for power/11n/A-MSDU/U-APSD settings, `iwl_enable_rx_ampdu()`, `iwl_enable_tx_ampdu()`, `iwl_amsdu_size_to_rxb_size()`.
- Dependencies: global `iwlwifi_mod_params`, Linux `BIT()`, logging via `pr_err`, and `KBUILD_MODNAME`.
- Integration role: many capability builders consult this header to mask firmware/NVM capabilities with operator policy (`disable_11n`, `disable_11ax`, `disable_11be`, A-MSDU size choice, restart policy elsewhere).
- Risks/study notes: helpers mix “policy override” and “validated conversion”; unsupported `amsdu_size` falls back to 4K after logging, so bad configuration degrades silently rather than hard-failing.
