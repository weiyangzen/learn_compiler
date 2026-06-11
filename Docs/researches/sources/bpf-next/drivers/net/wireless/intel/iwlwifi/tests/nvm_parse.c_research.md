# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/tests/nvm_parse.c

Source group: `group-002823-179c04333f3c`
Grouped report: `Docs/researches/groups/group-002823-179c04333f3c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/tests/nvm_parse.c`
Purpose: parameterized KUnit test for regulatory-flag derivation from NVM channel flags. Important symbols: `nvm_flag_cases[]`, `KUNIT_ARRAY_PARAM_DESC`, and `test_nvm_flags()` calling `iwl_nvm_get_regdom_bw_flags()`. Integration role: locks down 6 GHz VLP-related policy bits translated from NVM into nl80211 reg-rule flags. Risks/study notes: narrowly targeted test; it covers flag combinations, not full NVM parsing.
