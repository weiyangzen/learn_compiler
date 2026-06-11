# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/close_clears_pmcc_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/close_clears_pmcc_test.c`
Verifies that closing an EBB event removes PMU userspace access: after taking at least one EBB, it closes the event and expects `catch_sigill(write_pmc1)` to succeed, while reads of EBB-specific registers remain allowed. Dependencies are `ebb.c` state setup and `SIGILL` trapping; study focus is PMCC cleanup semantics.
