# Research: sources/bpf-next/drivers/crypto/caam/dpseci-debugfs.c

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/dpseci-debugfs.c`
- Purpose: debugfs support for DPAA2 SEC interface queue statistics.
- Important symbols: `dpseci_dbg_fqs_show()` prints pending frame/byte counts for each Rx and Tx VFQID using `dpaa2_io_query_fq_count()`. `dpaa2_dpseci_debugfs_init()` creates a root dir named after the device and a `fq_stats` file.
- Dependencies: debugfs, seq_file helpers via `DEFINE_SHOW_ATTRIBUTE`, DPAA2 private state from `caamalg_qi2.h`, and DPAA2 I/O query APIs.
- Integration role: optional observability for DPSECI-backed CAAM operation on DPAA2 systems.
- Risks: query failures are silently skipped per queue, so output may be partial without an explicit error summary.
- Study notes: this file is narrowly scoped; the operational meaning of the queues depends on the larger DPAA2 CAAM path not shown here.
