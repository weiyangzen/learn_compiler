# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/bhrb_no_crash_wo_pmu_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/bhrb_no_crash_wo_pmu_test.c`
Purpose: ensures enabling branch-stack sampling does not crash even on generic-compat/no-PMU environments. Important symbols/config: uses a software perf event with `PERF_SAMPLE_BRANCH_STACK`; return code is intentionally ignored. Integration role: crash-regression coverage for unsupported environments rather than functional PMU validation. Risks/study notes: because success/failure of `event_open()` is ignored, the only assertion is “no kernel/userspace crash”.
