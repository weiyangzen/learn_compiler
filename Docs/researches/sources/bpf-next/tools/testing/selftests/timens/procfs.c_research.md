# Research: sources/bpf-next/tools/testing/selftests/timens/procfs.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/timens/procfs.c`
Purpose: validates that `/proc/uptime` and `/proc/stat`’s `btime` reflect time namespace offsets appropriately. Important symbols are namespace fd management (`parent_ns`, `child_ns`), `read_proc_uptime()`, `read_proc_stat_btime()`, and checks against `TEN_DAYS_IN_SEC`. Integration role: tests procfs presentation, complementing syscall/vDSO-centric timens tests. Risks/study notes: `read_proc_uptime()` stores centiseconds directly into `tv_nsec` without converting to nanoseconds, but the test only compares seconds so this does not currently matter.
