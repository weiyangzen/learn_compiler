# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/instruction_count_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/instruction_count_test.c`
EBB-based instruction-count validation: counts `PM_RUN_INST_CMPL` on PMC4 using EBB overflows instead of plain perf reads, calibrates overhead, toggles `MMCR0_FC` around the instruction loop, and checks counts across several magnitudes. Dependencies are the custom `pmc4_ebb_callee()` and the common 32-instruction loop; study note is that it bridges raw PMC overflow accounting with higher-level perf expectations.
