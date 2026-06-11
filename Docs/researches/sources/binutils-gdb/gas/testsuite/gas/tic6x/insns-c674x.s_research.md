# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/insns-c674x.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/insns-c674x.s`
Purpose: huge positive corpus for the C674x instruction set, covering predicates, unit variants, register crosspaths, immediates, packed operations, loads/stores, control flow, MVCs, floating-point, SIMD, and raw instruction-word spot checks. Symbol `f` anchors the program; `.nocmp` disables compaction so the test targets full-width encodings. Integration role is the primary C674x assembler acceptance/encoding suite; risks are broad but especially packet/unit resource rules, immediate range encoding, and architecture-specific operand legality.
