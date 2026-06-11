# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/libarena_asan.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/libarena_asan.c`
Purpose: ASAN-enabled companion suite for libarena, gated on `HAS_BPF_ARENA_ASAN`. Important symbols are `libarena_asan_init()`, `run_libarena_asan_test()`, `verify_test_stderr()`, and the same reserve/reset pattern as the non-ASAN suite. Dependencies: ASAN-capable LLVM build, userspace libarena ASAN helpers, and `libarena/libarena_asan.skel.h`. Risks/study notes: when the feature macro is absent the whole test cleanly skips, so build configuration is part of the test surface.
