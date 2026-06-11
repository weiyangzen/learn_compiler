# Research: sources/bpf-next/tools/testing/selftests/breakpoints/Makefile

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/breakpoints/Makefile`
- Purpose: arch-gated build manifest for breakpoint selftests.
- Important symbols: normalizes `ARCH` to x86/aarch64 buckets; always builds `step_after_suspend_test`; conditionally adds `breakpoint_test` or `breakpoint_test_arm64`.
- Dependencies: inherits common selftest build behavior from `../lib.mk`.
- Integration role: keeps arch-specific ptrace/debug-register tests out of unsupported builds.
- Risks: arch normalization is simple string rewriting; unusual arch names may miss the intended target.
- Study notes: this directory is explicitly split by hardware breakpoint ABI differences rather than hiding them behind `#ifdef`s in one file.
