# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16e-jrc.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e-jrc.s`
Tests generation of compact jump encodings by assembling `jalr $31,$2`, `jr $31`, and a following `li`. The key study note is that the comments expect canonicalization into `jalrc/jrc` opcodes rather than preserving generic forms.
