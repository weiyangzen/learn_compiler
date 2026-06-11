# Research: sources/bpf-next/tools/testing/selftests/x86/avx.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/avx.c`
- Purpose: runs shared xstate tests for AVX/AVX-512 related features.
- Important symbols/config: sequential `test_xstate()` calls for `XFEATURE_YMM`, `XFEATURE_OPMASK`, `XFEATURE_ZMM_Hi256`, `XFEATURE_Hi16_ZMM`.
- Dependencies: `xstate.h`; build flags in the Makefile intentionally disable compiler AVX generation for `avx_64`.
- Integration role: checks kernel handling of increasingly large SIMD xstate components with one small driver program.
- Risks/study notes: assumes `test_xstate()` correctly skips unsupported features; no local assertions beyond invoking that helper.
