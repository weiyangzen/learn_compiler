# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-mix.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-mix.c`
Primary TU for the same mix test: it includes `fission-mix.h`, defines global `struct s foo`, provides `func`, and `main` mutates `foo.x` before calling `func`. Dependencies are limited to the shared header; integration role is providing another CU that references the same struct type so the test harness can combine regular and split/type-unit debug data. Risk is minimal at runtime; the useful study note is that the executable logic is intentionally trivial so only debug-type sharing matters.
