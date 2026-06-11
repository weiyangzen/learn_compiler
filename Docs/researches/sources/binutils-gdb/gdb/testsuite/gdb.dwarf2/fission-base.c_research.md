# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-base.c

Source group: `group-000386-9df6f7e10a36`
Grouped report: `Docs/researches/groups/group-000386-9df6f7e10a36_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-base.c`
Purpose: readable source origin for `fission-base.S`.

Important symbols/configuration: `func(int arg)` returns `arg + 1`; `main()` returns `func(-1)`. No headers, globals, or complex control flow.

Dependencies: none beyond a C compiler.

Integration role: serves as the simple program from which the split-DWARF assembly fixture was originally derived. Its simplicity keeps the debug structure easy to reason about while the assembly layers on the interesting fission metadata.

Risks: like the other provenance-only source, it can diverge from the checked-in `.S` if modified without regenerating or re-massaging the assembly.

Study notes: useful mainly for mapping source line numbers to the assembly/DWARF in `fission-base.S`; the runtime logic itself is intentionally trivial.
