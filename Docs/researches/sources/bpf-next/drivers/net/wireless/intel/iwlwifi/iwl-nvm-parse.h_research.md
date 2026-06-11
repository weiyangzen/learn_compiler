# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-nvm-parse.h

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-nvm-parse.h`
- Purpose: public interface for NVM parsing, external NVM loading, MCC/regdomain parsing, and capability flag definitions used by parser/tests.
- Important symbols: `enum iwl_nvm_sbands_flags`, `struct iwl_reg_capa`, `enum iwl_nvm_channel_flags`, `struct iwl_nvm_section`, parser/getter prototypes, optional KUnit export for `iwl_nvm_get_regdom_bw_flags()`.
- Dependencies: cfg80211 types, `iwl-nvm-utils.h`, and MEI NVM definitions.
- Integration role: shared contract between transport/opmode/NVM-loading code and the parser implementation.
- Risks/study notes: channel-flag semantics are context-sensitive, especially comments noting differences when LAR is enabled; callers must own/freeze returned allocations (`iwl_nvm_data`, regdomain, NVM section buffers).
