# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/error-dump.h

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/error-dump.h`
- Purpose: shared wire/storage format definitions for legacy and INI firmware dumps.
- Important symbols/configuration: legacy dump type enum `iwl_fw_error_dump_type`, file/TLV structs like `iwl_fw_error_dump_file`, `iwl_fw_error_dump_data`, FIFO/memory/PRPH/paging payload structs, and the newer INI dump family (`iwl_fw_ini_error_dump_data`, `iwl_fw_ini_error_dump_header`, `iwl_fw_ini_error_dump_range`, monitor/error-table/special-memory variants).
- Dependencies/integration: consumed directly by `dbg.c` for size calculations and serialization, and by any parser tooling that reads devcoredump output.
- Risks: many structs are `__packed` and ABI-sensitive; duplicated constants like `MAX_NUM_LMAC` appear here and must stay aligned with runtime/shared-memory logic elsewhere; `iwl_fw_error_next_data()` trusts the serialized `len` field, so malformed dumps would desynchronize parsing.
- Study notes: separate the two formats mentally: legacy dump entries are `type + len + raw payload`; INI dumps wrap regions, ranges, and optional type-specific headers.
