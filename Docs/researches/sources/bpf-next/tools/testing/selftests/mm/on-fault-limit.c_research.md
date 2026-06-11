# Research: sources/bpf-next/tools/testing/selftests/mm/on-fault-limit.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/on-fault-limit.c`
- Purpose/integration: single regression test ensuring `mlockall(MCL_ONFAULT | MCL_FUTURE)` still respects `RLIMIT_MEMLOCK` when a later `MAP_POPULATE` mapping exceeds that limit.
- Key points: it reads the current memlock rlimit, enables on-fault locking, then expects a `MAP_POPULATE` anonymous mapping of `2 * rlim_max` to fail; dependencies are only mlock/mmap/rlimit and kselftest; risks/study notes: it skips root explicitly because elevated privilege can bypass the intended limit semantics.
