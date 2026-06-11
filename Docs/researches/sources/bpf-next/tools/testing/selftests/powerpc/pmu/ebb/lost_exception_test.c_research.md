# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/lost_exception_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/lost_exception_test.c`
Attempts to reproduce a hardware/kernel race where an EBB is lost across context switch (`CPU_FTR_PMAO_BUG`): it uses a small sample period, repeatedly calls `sched_yield()`, and slightly perturbs the period to move the overflow point around. It is effectively a long-running stress reproducer with timeout-based failure semantics.
