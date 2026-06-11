# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-sse-stack-align.S

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-sse-stack-align.S`
Purpose: compiler-generated assembly snapshot for SSE stack-alignment behavior. It defines `foo`, `f`, `test_g0`..`test_g4`, and `main` with `.cfi_*` metadata and `movaps`-based aligned stack locals, giving GDB a real prologue/ABI pattern to analyze. Integration role is frame/prologue handling under 16-byte stack alignment requirements. Risk/study note: this is effectively frozen compiler output; instruction order and CFA directives are part of the test.
