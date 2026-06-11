# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/Makefile

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/Makefile`
Builds the EBB test suite, forces 64-bit and disables PIE when supported because the assembly EBB handler expects fixed ABI semantics, and links all tests against `ebb.c`, `ebb_handler.S`, tracing, busy-loop, shared PMU/event/lib sources. The no-PIE logic is a crucial build constraint here.
