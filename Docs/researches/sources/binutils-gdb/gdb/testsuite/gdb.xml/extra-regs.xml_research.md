# Research: sources/binutils-gdb/gdb/testsuite/gdb.xml/extra-regs.xml

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/extra-regs.xml`
Purpose: rich target description covering vectors, unions, structs, bitfields, flags, enums, and grouped registers. Important symbols/config: types `v4int8`, `v2int16`, `vecint`, `struct1`, `struct2`, `flags`, `mixed_flags`, enum `Z_values`, registers `extrareg`, `uintreg`, `vecreg`, `unionreg`, `structreg`, `bitfields`, `groupreg`. Dependencies/role: includes `core-regs.xml`, then extends it with extra features for XML/tdesc parsing and pretty-printing. Risks/study notes: deliberately mixes elided types, anonymous fields, and enum-backed flags to cover parser edge cases.
