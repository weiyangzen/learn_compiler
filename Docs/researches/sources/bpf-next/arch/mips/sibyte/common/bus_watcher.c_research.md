# Research: sources/bpf-next/arch/mips/sibyte/common/bus_watcher.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sibyte/common/bus_watcher.c`
- Purpose: interrupt-driven monitoring and aggregation of SiByte bus/L2/memory error counters, with optional `/proc/bus_watcher` reporting and optional trace-buffer capture.
- Key symbols: `struct bw_stats_struct bw_stats`, `check_bus_watcher()`, `bw_proc_show()`, `sibyte_bw_int()`, `sibyte_bus_watcher()`.
- Dependencies/integration: reads SoC-specific SCD bus-watcher registers, requests `K_INT_BAD_ECC`, `K_INT_COR_ECC`, and `K_INT_IO_BUS`, optionally publishes procfs output, and may control the trace engine under `CONFIG_SIBYTE_BW_TRACE`.
- Risks/study notes: stats are global and updated from IRQ context without locking against procfs reads. The interrupt handler destructively reads and clears hardware status, so later diagnostics depend on the cached software snapshot.
