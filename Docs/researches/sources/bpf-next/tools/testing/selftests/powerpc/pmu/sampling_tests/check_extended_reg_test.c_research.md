# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/check_extended_reg_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/check_extended_reg_test.c`
Purpose: checks whether the platform accepts extended interrupt-register masks for sampling. Important symbols/config: `platform_extended_mask = perf_get_platform_reg_mask()` and `check_extended_regs_support()`, gated to ISA 3.0+ and non-generic-compat PMU. Integration role: capability probe turned into a selftest. Risks/study notes: meaningful mostly as a driver/kernel capability check; actual register decoding is delegated to `misc.c`.
