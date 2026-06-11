# Research: sources/bpf-next/tools/testing/selftests/proc/proc-self-isnt-kthread.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-self-isnt-kthread.c`
- Purpose: sanity-check that `/proc/self/status` marks a normal userspace task as not a kernel thread.
- Important symbols: reads status file and asserts presence of `Kthread:\t0\n`.
- Dependencies/integration: only depends on procfs status formatting.
- Risks/study notes: exact substring match makes it sensitive to status-field renames or formatting changes.
