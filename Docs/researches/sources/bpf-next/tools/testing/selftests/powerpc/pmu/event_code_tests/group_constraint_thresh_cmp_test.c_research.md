# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_thresh_cmp_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_thresh_cmp_test.c`
Purpose: validates grouped threshold-compare compatibility, with POWER10+ using `attr.config1` and POWER9 encoding threshold in raw config. Important symbols/config: `p9_*` and `p10_*` event codes, `leader.attr.config1 = 1000/2000`, and `have_hwcap2(PPC_FEATURE2_ARCH_3_1)` split. Integration role: bridges raw-event and auxiliary-config threshold programming across PMU generations. Risks/study notes: especially useful because `config1` is easy to mishandle in drivers; this file explicitly checks that path.
