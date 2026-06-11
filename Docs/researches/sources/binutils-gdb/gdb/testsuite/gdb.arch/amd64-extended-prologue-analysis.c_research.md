# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-extended-prologue-analysis.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-extended-prologue-analysis.c`
Minimal source that forces `foo` to allocate stack space and emit an extended prologue; `bar` is `noinline` to keep calls visible and `volatile char s[256]` prevents stack elision. Important behavior is the loop filling `s`, then summing four `bar` calls into `a`. It depends only on standard C and compiler attributes, and serves as the source provenance for the paired `.S` file. Study note: the comment documents the exact prologue shape GDB is expected to skip through before CFI becomes sufficient for unwinding.
