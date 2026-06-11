# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/sframe-pltgot-1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/sframe-pltgot-1.s`
Purpose: function `foo` alternates `call funcN@plt` and `movq funcN@GOTPCREL` for four symbols under CFI. Integration role is SFrame plus PLT/GOT relocation coexistence test. Minimal logic but many relocation sites.
