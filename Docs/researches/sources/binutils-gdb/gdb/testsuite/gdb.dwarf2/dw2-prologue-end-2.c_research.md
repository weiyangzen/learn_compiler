# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-prologue-end-2.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-prologue-end-2.c`
- Purpose: C source with multiple labeled points inside `main` to test prologue-end decisions across sequential local initializations.
- Important symbols/configuration: labels `foo_label`, `foo_end`, `bar_label`, `bar_end`; locals `main`, `foo`, `bar` initialized in sequence.
- Dependencies/integration: integration value is in compiler-emitted line/prologue metadata plus stable inline-asm labels.
- Risks/study notes: intentionally shadows the function name with local `int main = 1`; no other logic besides return-value accumulation.
