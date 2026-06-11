# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_l2l3_sel_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_l2l3_sel_test.c`
Purpose: checks ISA v3.1-only group constraint on `l2l3_sel` MMCR0 field. Important symbols/config: `have_hwcap2(PPC_FEATURE2_ARCH_3_1)` gate, leader `0x010000046080`, and pass/fail siblings that differ only in L2/L3 selector bits. Integration role: POWER10+/ISA 3.1 coverage for newer event-code fields. Risks/study notes: hard-gated to v3.1, so generic-compat or older hardware skips all coverage.
