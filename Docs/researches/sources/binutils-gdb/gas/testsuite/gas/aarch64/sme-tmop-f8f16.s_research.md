# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-f8f16.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-f8f16.s`
Valid `ftmopa` cases using 8-bit tuple/scalar inputs and halfword ZA accumulation (`za?.h`). The operand matrix is identical in shape to the other TMOP smoke files, but here the element widths force a different encoding/validation path. It mainly guards width-sensitive parsing and tuple-element-kind checks.
