# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_debugfs.c

Source group: `group-002384-a3ecf44b51a7`
Grouped report: `Docs/researches/groups/group-002384-a3ecf44b51a7_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_debugfs.c`
- Purpose: optional debugfs exposure for ENA PHC statistics.
- Important symbols: `phc_stats_show()`, `ena_debugfs_init()`, `ena_debugfs_terminate()`.
- Dependencies: compiled only under `CONFIG_DEBUG_FS`; depends on `ena_adapter` from `ena_netdev.h` and PHC helpers from `ena_phc.h`.
- Integration role: creates a per-device debugfs directory and a read-only `phc_stats` file, surfacing counters maintained by `ena_com_phc_get_timestamp()`.
- Risks: no error handling for failed `debugfs_create_dir/file`; this is typical for debugfs but means missing nodes fail silently.
- Study notes: useful for correlating PHC busy/error behavior with the low-level stats fields in `struct ena_com_stats_phc`.
