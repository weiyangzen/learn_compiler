# Research: sources/bpf-next/tools/testing/selftests/proc/proc-multiple-procfs.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-multiple-procfs.c`
- Purpose: verifies that separately mounted procfs instances with different `hidepid` options are distinct superblocks.
- Important symbols: mounts procfs twice under temp dirs, stats `meminfo` in each mount, then asserts `st_dev` differs.
- Dependencies/integration: uses `mkdtemp`, `mount("proc", ..., "hidepid=N")`, `stat`, and `umount`.
- Risks/study notes: leaves temp directories behind; only checks device number separation, not per-mount behavioral differences.
