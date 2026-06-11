# Research: sources/bpf-next/tools/testing/selftests/powerpc/math/vsx_preempt.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/math/vsx_preempt.c`
Stress test for VSX preservation across preemption: TLS `varray[24]` uses the first 12 vectors as expected data and the second 12 as scratch for captured live VSX state, with `vsx_memcmp()` checking for zeroed/corrupted registers. It depends on `preempt_vsx()` and `PPC_FEATURE_HAS_VSX`; the notable risk is again probabilistic coverage, though the explicit zero-detection improves failure diagnosis.
