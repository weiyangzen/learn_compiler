# Research: sources/bpf-next/drivers/remoteproc/remoteproc_debugfs.c

Source group: `group-003137-195cb0233001`
Grouped report: `Docs/researches/groups/group-003137-195cb0233001_research.md`

## `sources/bpf-next/drivers/remoteproc/remoteproc_debugfs.c`
- Exposes debug/runtime control via debugfs: processor name, recovery toggling, crash injection, resource-table dump, carveout inspection, trace buffers, and coredump mode selection.
- Important symbols: `rproc_coredump_write()`, `rproc_recovery_write()`, `rproc_crash_write()`, `rproc_rsc_table_show()`, `rproc_carveouts_show()`, and trace helpers `rproc_create_trace_file()` / `rproc_remove_trace_file()`.
- Dependencies: debugfs/seq_file helpers, `rproc_da_to_va()` for trace reads, `rproc_trigger_recovery()` and `rproc_report_crash()` from core, and resource-table structures from `linux/remoteproc.h`.
- Integration role: created per-rproc by `rproc_create_debug_dir()` during `rproc_add()`; trace files are added dynamically from firmware trace resources.
- Risks: write handlers use simple string matching on raw `count`, so caller formatting matters; trace reads assume the mapped memory contains a bounded C string and otherwise fallback only when DA translation fails.
- Study notes: this file is the easiest way to inspect live framework state without instrumenting core paths; `resource_table` output mirrors the parsed firmware contract closely.
