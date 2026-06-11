# Research: sources/bpf-next/drivers/scsi/snic/snic_stats.h

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic_stats.h`
- Purpose: defines per-host statistics structures and inline counter-update helpers.
- Important symbols/deps: `struct snic_stats` and substructures for IO, abort, reset, firmware, and misc counters; `snic_stats_update_active_ios()` and `snic_stats_update_io_cmpl()`.
- Risks/study notes: counters are mostly `atomic64_t`; `io_cmpl_skip` is a reset-related adjustment knob used to avoid counting already-active IOs incorrectly after a debugfs stats reset.
