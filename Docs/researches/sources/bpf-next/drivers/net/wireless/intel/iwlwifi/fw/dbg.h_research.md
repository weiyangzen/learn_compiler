# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/dbg.h

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/dbg.h`
- Purpose: public interface and inline policy helpers for firmware debug collection, trigger handling, paging/D3 dump eligibility, and recording state.
- Important symbols/configuration: `struct iwl_fw_dump_desc`, `struct iwl_fw_dbg_params`, exported APIs like `iwl_fw_dbg_collect_desc()`, `iwl_fw_dbg_error_collect()`, `iwl_fw_start_dbg_conf()`, and trigger macros/helpers such as `iwl_fw_dbg_trigger_enabled()`, `iwl_fw_dbg_trigger_on()`, and `iwl_fw_dbg_trigger_simple_stop()`.
- Dependencies/integration: pulls in runtime state, dump/file format headers, command/TLV ABI headers, and uses `fw_has_capa()` plus transport state (`iwl_trans_dbg_ini_valid()`) to switch between legacy and INI behavior.
- Risks: several helpers mutate shared runtime state inline (`non_collect_ts_start[]`, error IDs, `dump.conf`, `rec_on`) and assume callers already hold the right external synchronization; the trigger macros require compile-time constant IDs and will fail hard on misuse.
- Study notes: this file is the policy layer for `dbg.c`; the most useful entrypoints are the trigger-window helpers, `iwl_fw_dbg_is_d3_debug_enabled()`, and `iwl_fw_dbg_is_paging_enabled()` because they explain why many dump paths are conditional.
