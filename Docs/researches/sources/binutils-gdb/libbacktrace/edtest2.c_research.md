# Research: sources/binutils-gdb/libbacktrace/edtest2.c

Source group: `group-000509-61a3819f1b97`
Grouped report: `Docs/researches/groups/group-000509-61a3819f1b97_research.md`

## `sources/binutils-gdb/libbacktrace/edtest2.c`

- Purpose: Companion translation unit for `edtest.c`; contributes a separate stack frame so the test can verify cross-file symbol and filename resolution.
- Important symbols:
  - `f2(int x)` calls `f3(x, __LINE__) + 3`, preserving its own frame by returning an adjusted value.
  - Manual `extern` declarations for `f2` and `f3`; the file intentionally has no includes.
- Dependencies: linked with `edtest.c`; relies on the matching prototypes there and on the backtrace test harness indirectly through `f3`.
- Integration role: provides the middle frame in the `test1 -> f2 -> f3` chain. `edtest.c` explicitly checks that this frame resolves to function `f2` and filename `edtest2_build.c`.
- Risks:
  - No headers means no compile-time protection beyond the handwritten prototypes.
  - Filename expectations are externally coupled to how this source is built or renamed in the test setup.
- Study notes: this file is deliberately minimal; its main job is to create a distinct TU boundary and a stable `__LINE__` anchor for the test’s expected backtrace.
