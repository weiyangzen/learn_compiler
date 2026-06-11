# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vp2intersect.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vp2intersect.s`
Positive AVX-512 VP2INTERSECT coverage for XMM/YMM/ZMM register and memory operands, including legal scalar-broadcast forms and Intel `dword bcst` / `qword bcst` spellings. No label is needed; the file directly exercises `%k` destinations and size-dependent broadcast factors, so it integrates with EVEX operand parsing and mask-destination handling. Study note: it is a compact reference for how GAS spells VP2INTERSECT across both syntaxes.
