# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_ind_call_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_ind_call_test.c`
Purpose: ISA 3.1-only validation of MMCRA `ifm` for indirect-call branch sampling. Important symbols/config: workload `indirect_branch_loop()`, `PERF_SAMPLE_BRANCH_IND_CALL`, expected `IFM_IND_BRANCH = 0x2`. Integration role: checks BHRB programming for a mode unavailable on POWER9. Risks/study notes: relies on `branch_loops.S` behavior, which is not visible in this subset.
