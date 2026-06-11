# Research: sources/binutils-gdb/libbacktrace/mtest.c

Source group: `group-000511-65c1c80f9515`
Grouped report: `Docs/researches/groups/group-000511-65c1c80f9515_research.md`

## `sources/binutils-gdb/libbacktrace/mtest.c`
- Purpose: regression test for minidebuginfo handling, especially symbol-only backtraces from `.gnu_debugdata`.
- Important symbols: `callback_mtest`, `test1`/`f2`/`f3`, `test3`/`f22`/`f23`, `test5`, global `addrs`, global `state`.
- Key behavior: verifies `backtrace_full` and `backtrace_simple` capture frames, then falls back to `backtrace_syminfo` when `function` names are absent, which is expected for minidebug-only data.
- Dependencies: public libbacktrace APIs, `BACKTRACE_SUPPORTED`, `BACKTRACE_SUPPORTS_DATA`, helpers from `testlib.h`.
- Integration role: ensures degraded-symbol environments still provide usable function names and data-symbol lookup.
- Risks: some diagnostics print `all[0].function` in checks for frames 1 and 2, so failure text can misreport the actual bad frame; test expectations depend on non-tailcall, non-inlined codegen.
- Study notes: useful for understanding intended fallback from file/line lookup to symbol-table lookup.
