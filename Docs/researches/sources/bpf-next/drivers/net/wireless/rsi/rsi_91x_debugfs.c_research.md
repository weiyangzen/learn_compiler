# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_debugfs.c

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_debugfs.c`
- Purpose: debugfs diagnostics for RSI driver state, versioning, SDIO stats, and runtime debug-zone control.
- Important symbols: seq-file readers/openers for `version`, `stats`, `debug_zone`, `sdio_stats`; `rsi_init_dbgfs()` and `rsi_remove_dbgfs()`.
- Configuration: built only when `CONFIG_RSI_DEBUGFS` is enabled; the file list is statically described by `dev_debugfs_files[]`.
- Dependencies: debugfs, seq_file, RSI common/adapter state, and SDIO-private stats structures.
- Integration role: exposes driver internals for debugging and support without affecting the datapath.
- Risks: `debug_zone` is writable and directly updates global `rsi_zone_enabled`; the implementation assumes `adapter->num_debugfs_entries` matches the static array length supplied elsewhere.
- Study notes: the status output emphasizes FSM state and per-queue TX counters, which complements the queueing logic in `rsi_91x_core.c`.
