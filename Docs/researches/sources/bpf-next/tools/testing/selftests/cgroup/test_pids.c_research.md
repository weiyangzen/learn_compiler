# Research: sources/bpf-next/tools/testing/selftests/cgroup/test_pids.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/test_pids.c`
- Purpose: validates `pids.max` enforcement and `pids.events` accounting.
- Important symbols: `test_pids_max()` confirms a second child creation fails with `EAGAIN` when the limit is hit; `test_pids_events()` checks that when `pids_localevents` is enabled, the `max` event is counted on the cgroup holding the limit rather than the child that failed.
- Dependencies: pids controller on cgroup v2 plus optional `pids_localevents` feature exposure.
- Integration role: narrow controller-specific ABI regression.
- Risks: semantics depend on the kernel feature flag; the test temporarily moves the current process into the limited cgroup and must restore it.
- Study notes: this is a good example of the suite distinguishing resource limit enforcement from event-accounting location.
