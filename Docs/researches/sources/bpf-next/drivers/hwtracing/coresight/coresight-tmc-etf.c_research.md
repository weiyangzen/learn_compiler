# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-tmc-etf.c

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tmc-etf.c`
- Purpose: ETB/ETF-specific TMC operations for sink mode, link mode, perf AUX buffering, sysfs buffer handling, and panic-time crash sync.
- Important symbols: hardware enable/disable helpers for ETB circular-buffer mode and ETF FIFO mode, sysfs trace extraction `tmc_etb_get_sysfs_trace()`, sink/link ops (`tmc_enable_etf_sink*`, `tmc_disable_etf_sink`, `tmc_enable_etf_link`, `tmc_disable_etf_link`), perf buffer plumbing (`tmc_alloc_etf_buffer`, `tmc_set_etf_buffer`, `tmc_update_etf_buffer`), crash sync `tmc_panic_sync_etf()`, and read prepare/unprepare for `/dev` access.
- Dependencies: TMC core helpers from `coresight-tmc-core.c`, perf AUX infrastructure, `coresight-etm-perf.h`, spinlocks, circular-buffer math, and CoreSight claim/disclaim/path mode APIs.
- Integration role: supplies the `tmc_etb_cs_ops` and `tmc_etf_cs_ops` tables used by TMC core. It is where runtime mode semantics diverge: sysfs sink mode uses an allocated RAM buffer, perf mode streams into perf AUX pages, and ETF link mode behaves as a FIFO in a path.
- Risks: several paths rely on `csdev->refcnt`/`drvdata->reading` to exclude conflicting uses; snapshot vs non-snapshot perf handling changes truncation semantics; sysfs read/unprepare can restart hardware automatically, which makes buffer lifetime/state transitions subtle.
- Study notes: `tmc_update_etf_buffer()` is the key perf path. It flushes/stops hardware, copies out RAM contents into AUX pages, optionally inserts a barrier packet on wrap, then re-enables capture if the event remains active.
