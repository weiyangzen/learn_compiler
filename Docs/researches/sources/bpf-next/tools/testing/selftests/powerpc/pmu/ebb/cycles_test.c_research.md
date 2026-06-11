# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cycles_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cycles_test.c`
Basic EBB smoke test: counts user cycles on PMC1, enables a standard EBB handler, spins until 10 EBBs arrive, and checks aggregate PMC count against `ebb_count * sample_period` with tolerance. It is the canonical reference case for the EBB helper stack.
