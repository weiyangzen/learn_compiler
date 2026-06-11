# Research: sources/binutils-gdb/ld/testsuite/ld-sh/vxworks1-lib.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks1-lib.s`
SH VxWorks shared-library style PLT/GOT/TEXTREL test. `_foo` loads `___GOTT_BASE__`/`___GOTT_INDEX__`, accesses `x@GOT`, mutates `*x`, then uses `bsrf` to reach `_slocal`, `_sglobal@PLT`, and `_sexternal@PLT`; local/global function definitions and a data pointer to `_slocal` are also emitted. Integration targets VxWorks GOT-base conventions and call-stub generation. Risk/study: mixed direct/local and PLT calls in one function are the core coverage.
