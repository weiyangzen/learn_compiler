# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_heartbeat_dbgfs.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_heartbeat_dbgfs.c`
Purpose/role: exposes heartbeat state, counters, config, and optional error injection via debugfs files. Important symbols: `adf_hb_stats_read()`, `adf_hb_status_read()`, `adf_hb_cfg_{read,write}()`, `adf_hb_error_inject_write()`, and `adf_heartbeat_dbgfs_add/rm()`.
Dependencies/integration: depends on heartbeat core APIs, admin timer programming, and `debugfs_create_file`; added/removed from the device debugfs tree by higher-level debugfs orchestration. Risks/study notes: config writes reprogram firmware live and reuse the same conversion logic as startup, but input validation is minimal; `inject_error` accepts exactly two bytes (`"1\n"` style), and status flattens all non-alive states to `-1`.
