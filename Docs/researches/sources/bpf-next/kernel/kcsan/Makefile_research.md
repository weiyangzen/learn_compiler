# Research: sources/bpf-next/kernel/kcsan/Makefile

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/kcsan/Makefile`
- Purpose: build rules for KCSAN runtime, debugfs/reporting, and tests.
- Important symbols/configuration: disables self-instrumentation with `KCSAN_SANITIZE := n`, `KCOV_INSTRUMENT := n`, `UBSAN_SANITIZE := n`; strips ftrace from key runtime objects; sets `CFLAGS_core.o` to reduce stack and disable branch profiling; conditionally builds `selftest.o` and `kcsan_test.o`.
- Dependencies: `CONFIG_KCSAN_SELFTEST` and `CONFIG_KCSAN_KUNIT_TEST`.
- Integration role: prevents sanitizer recursion and controls which KCSAN support/test objects are part of the kernel.
- Risks: these flags are operationally critical; accidentally instrumenting KCSAN itself would invalidate runtime assumptions.
- Study notes: this file explains why several runtime objects can safely use low-level primitives and special calling patterns.
