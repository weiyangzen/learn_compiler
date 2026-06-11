# Research: sources/bpf-next/lib/zstd/common/debug.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zstd/common/debug.h`
- Debug/assert/logging infrastructure for zstd, with compile-time and runtime verbosity control.
- Important symbols/macros are `DEBUG_STATIC_ASSERT`, `DEBUGLEVEL`, `RAWLOG`, `DEBUGLOG`, and conditional `assert` / `g_debuglevel` declarations; it depends on `zstd_deps.h` when assertions or I/O are enabled.
- Study note: this is private plumbing, but many error macros in `error_private.h` route through it for richer diagnostics in debug builds.
