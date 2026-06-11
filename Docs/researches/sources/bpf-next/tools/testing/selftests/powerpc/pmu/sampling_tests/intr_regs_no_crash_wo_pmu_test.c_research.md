# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/intr_regs_no_crash_wo_pmu_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/intr_regs_no_crash_wo_pmu_test.c`
Purpose: makes sure `PERF_SAMPLE_REGS_INTR` does not crash in unsupported environments. Important symbols/config: software event, `sample_period=1000`, `sample_type=PERF_SAMPLE_REGS_INTR`, ignored `event_open()` status. Integration role: safety regression test mirroring the BHRB no-crash case. Risks/study notes: no functional assertions beyond stability.
