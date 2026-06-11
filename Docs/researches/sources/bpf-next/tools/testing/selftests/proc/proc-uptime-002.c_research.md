# Research: sources/bpf-next/tools/testing/selftests/proc/proc-uptime-002.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-uptime-002.c`
- Purpose: same monotonicity check as `001`, but while repeatedly changing CPU affinity across possible CPUs.
- Important symbols: raw `sched_getaffinity`/`sched_setaffinity` wrappers discover mask size and iterate one-bit CPU masks; failed `setaffinity` calls are tolerated for nonexistent CPUs.
- Dependencies/integration: depends on affinity syscalls plus `proc-uptime.h`.
- Risks/study notes: good stress case for cross-CPU timebase consistency; still uses centisecond resolution and ignores restore of the original affinity mask.
