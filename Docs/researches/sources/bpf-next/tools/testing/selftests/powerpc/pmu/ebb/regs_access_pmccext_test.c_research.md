# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/regs_access_pmccext_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/regs_access_pmccext_test.c`
Post-close access-control test for ISA 3.1 group-B PMU registers: after a normal EBB run and event close, it expects `dump_ebb_state()` to SIGILL on CPUs with `PMCCEXT` semantics, otherwise it just dumps state. This complements `close_clears_pmcc_test` with newer ISA behavior.
