# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ranges-func-lo-cold.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ranges-func-lo-cold.c`
- Purpose: same logical scenario as the previous file, but with source order changed so the “cold” fragment sits before `bar` and `foo`.
- Important symbols/configuration: same key functions and labels, but declaration/definition order is `baz`, `foo_cold`, `bar`, `foo`, `main`.
- Dependencies/integration: used to vary actual addresses while testing the same non-contiguous function-range behavior.
- Risks/study notes: ordering differences matter for constructed low/high PCs and can expose different cache edge cases than the hi-cold variant.
