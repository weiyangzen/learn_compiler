# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cycles_with_freeze_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cycles_with_freeze_test.c`
Tests interaction between EBB overflows and manual `MMCR0_FC` freezing by toggling `counters_frozen` around the busy loop and using a custom handler that preserves `FC` when overflow happens during the frozen window. Important signals are `fc_cleared` and `ebbs_while_frozen`; study note is that it probes a subtle hardware/software race on freeze-bit ownership.
