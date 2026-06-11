# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/trace-crash.S

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/trace-crash.S`
Clang-generated x86_64 assembly and DWARF for a tiny `func`/`main` program, preserved to reproduce a tracepoint/debug-info crash. Important debug structures are a lexical block inside `func`, local variable `x`, frame-base blocks, and the overall DWARF2 CU emitted by Clang 3.3. Integration role is regression coverage for GDB trace or symbol-reading paths on Clang-style DWARF; risk is that even small debug-section edits can destroy the originally crashing layout.
