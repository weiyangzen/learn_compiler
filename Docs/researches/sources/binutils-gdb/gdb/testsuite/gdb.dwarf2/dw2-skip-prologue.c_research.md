# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-skip-prologue.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-skip-prologue.c`
- Purpose: emits labeled code regions for `func` and `fund` so custom DWARF can test skip-prologue behavior.
- Important symbols/configuration: static volatile `v`; labels `func_start/0/1/2/3/end` and mirrored `fund_*`; `main` returns `func() + fund()`.
- Dependencies/integration: companion `.S` file references all these labels and even aliases `fund`’s DWARF name to `func`.
- Risks/study notes: source logic is repetitive by design to create structurally similar instruction streams for debugger comparison.
