# Research: sources/binutils-gdb/sim/common/sim-assert.h

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-assert.h`
- Purpose: simulator-local assertion macros that route failures through simulator I/O/error handling instead of plain `assert`.
- Important symbols: `SIM_ASSERT(EXPRESSION)` reports with simulator descriptor `sd`; `ASSERT(EXPRESSION)` reports with `NULL`.
- Dependencies/integration: gated by `WITH_ASSERT`; uses `lbasename` from `libiberty.h` and `sim_io_error` from `sim-io.h`.
- Risks: `SIM_ASSERT` requires an in-scope `sd` variable; when `WITH_ASSERT` is unset these macros compile to no-ops, so invariants disappear completely in non-assert builds.
- Study notes: this is meant for framework code that wants simulator-aware diagnostics rather than libc abort behavior.
