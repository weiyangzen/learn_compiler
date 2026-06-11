# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/fork_cleanup_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/fork_cleanup_test.c`
Checks that `fork()` clears EBB/PMU state in the child: the child expects zeroed `BESCR`/`EBBHR`/`EBBRR`, `SIGILL` on `write_pmc1`, but still allows `event_read()` on the inherited fd. This is a lifecycle/regression test for PMU context sanitization across fork.
