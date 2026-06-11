# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-step-between-inline-func-blocks.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-step-between-inline-func-blocks.c`
- Purpose: same construction style as the previous file, but designed for stepping between different blocks within one inline function scenario.
- Important symbols/configuration: `LABEL(N)`, `volatile int global_var`, computed goto to `foo_label_6`, and a `#if 0` source scaffold naming `bar` and `foo`.
- Dependencies/integration: expects external DWARF shaping to attach inline-function block ranges onto this single concrete `foo`.
- Risks/study notes: as above, correctness depends more on later debug rewriting than on ordinary C semantics.
