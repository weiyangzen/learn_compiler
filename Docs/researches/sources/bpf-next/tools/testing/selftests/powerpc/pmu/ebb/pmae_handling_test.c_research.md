# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/pmae_handling_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/pmae_handling_test.c`
Tests that PMAE handling survives context switches even when the task yields inside the EBB handler with PMAE clear; the custom handler compares `MMCR0` before and after `sched_yield()`. This is a scheduler/PMU-state interaction test targeting restoration of precise PMU enable bits.
