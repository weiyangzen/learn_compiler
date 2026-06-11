# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/dprintf.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/dprintf.c`
Purpose: main `dprintf` feature test covering stdout/stderr, repeated function hits, and availability of `malloc` for debugger expressions. Key symbols/config: static `g`, `foo(int)` with `dprintf` and breakpoint comments, `gdb_unbuffer_output()`, `bar()` forcing `malloc/free` linkage. Dependencies/integration: includes `unbuffer_output.c`, uses `printf`/`fprintf`. Risks/study notes: arithmetic includes `g /= 2.5`, causing integer conversion side effects; that is acceptable because repeatability matters more than meaningful math.
