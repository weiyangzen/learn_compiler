# Research: sources/bpf-next/tools/testing/selftests/x86/test_FISTTP.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/test_FISTTP.c`
Purpose: checks `fisttp` truncation semantics and floating-point exception behavior for 16/32/64-bit integer stores. Important symbols: result globals `res16/res32/res64`, `test()` sequences for `1`, `pi`, `-pi`, and `ln2`, and `fetestexcept()` validation. Dependencies/integration: relies on x87 inline asm and `fenv.h`; signal handlers catch lack of CPU/kernel support. Risks/study notes: the `ln2` case specifically distinguishes truncate-toward-zero from round-to-nearest, so it is the semantic discriminator in the suite.
