# Research: sources/bpf-next/drivers/scsi/snic/snic_trc.c

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic_trc.c`
- Purpose: in-memory trace-ring implementation backing SNIC debug tracing.
- Important symbols/deps: `snic_get_trc_buf`, `snic_get_trc_data`, `snic_trc_init`, `snic_trc_free`; depends on `snic_glob->trc`, `vzalloc`/`vfree`, spinlocks, and debugfs init/term helpers.
- Risks/study notes: overwrite behavior advances `rd_idx` when the ring wraps and uses `ts == 0` as an in-progress marker; `SNIC_TRC_ENTRY_SZ` is assumed by sizing logic, so struct-size drift would matter.
