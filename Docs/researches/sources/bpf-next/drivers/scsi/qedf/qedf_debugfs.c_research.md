# Research: sources/bpf-next/drivers/scsi/qedf/qedf_debugfs.c

Source group: `group-003254-e99a7d51699b`
Grouped report: `Docs/researches/groups/group-003254-e99a7d51699b_research.md`

## `sources/bpf-next/drivers/scsi/qedf/qedf_debugfs.c`
Implements optional debugfs nodes for per-host runtime inspection and tuning: completion counts, debug mask, stop-I/O knob, I/O trace dump, driver stats, and firmware offload stats.

- Important symbols: global `qedf_dbg_root`, `qedf_dbg_host_init/exit`, `qedf_dbg_init/exit`, `qedf_debugfs_ops[]`, `qedf_dbg_fops[]`, and the handlers for `fp_int`, `debug`, `stop_io_on_error`, `io_trace`, `driver_stats`, `clear_stats`, `offload_stats`.
- Dependencies: debugfs, seq_file, per-CPU declarations, firmware stats via `qed_ops->get_stats()`, and many fields from `struct qedf_ctx` / `struct qedf_rport`.
- Integration role: operator/debug interface for live driver state, queue pressure, FIP/rport state, internal tracing, and firmware counters. `driver_stats` bridges libfc-visible state and driver-maintained counters.
- Risks: `qedf_dbg_host_init()` walks `dops`/`fops` in lockstep and assumes both arrays stay aligned. Several reads format directly from mutable arrays/state; locking is used for I/O trace but not for many summary counters, so output is best-effort. `qedf_dbg_stop_io_on_error_cmd_write()` reads fixed 6 bytes and compares string prefixes, which is permissive and brittle.
- Study notes: `driver_stats` is especially useful for understanding runtime relationships: FIP state, selected FCF, free I/O requests, SGE-path counts, and offloaded ports.
