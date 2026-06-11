# Research: sources/bpf-next/include/soc/qcom/cmd-db.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/qcom/cmd-db.h`
- Purpose: API for Qualcomm Command DB lookups, used to resolve resource IDs to RPMh/ARC/VRM/BCM metadata.
- Important symbols: `enum cmd_db_hw_type`, `cmd_db_read_addr`, `cmd_db_read_aux_data`, `cmd_db_match_resource_addr`, `cmd_db_read_slave_id`, `cmd_db_ready`.
- Dependencies: `<linux/err.h>` and config gating via `IS_ENABLED(CONFIG_QCOM_COMMAND_DB)`.
- Integration role: consumers can compile unconditionally and get either real implementations or stubbed `-ENODEV`/`ERR_PTR` behavior when the feature is disabled.
- Risks: stub semantics are asymmetric: `cmd_db_read_addr()` returns `0`, while others return errors. Callers must treat address `0` carefully to avoid false success.
- Study notes: this is a standard kernel optional-provider header pattern; audit callers for proper error handling under the disabled-config case.
