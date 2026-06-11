# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/Makefile

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/Makefile`
Purpose: build manifest for PMU sampling/MMCR validation tests. Important config: `TEST_GEN_PROGS` lists MMCR/MMCRA/BHRB/extended-reg binaries, includes shared lib/flags makefiles, forces `-m64`, and links against `event.c`, `lib.c`, `misc.c`, `loop.S`, and `branch_loops.S`. Integration role: centralizes the sampling-test suite and its common low-level dependencies. Risks/study notes: many tests depend on assembly helpers and shared decode logic in `misc.*`, so breakage there is cross-cutting.
