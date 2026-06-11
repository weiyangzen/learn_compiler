# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-9-invalid.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-9-invalid.s`
Negative test for SME2 ZA accumulation instructions (`add`, `sub`, `fadd` families) in both ZA-array and tuple-vector forms. It attacks row selector ranges (`w7`, `w12`, bad column/range syntax), illegal `vgx` modifiers, mismatched tuple widths, wrong element types, and malformed destructive tuple ALU operands. Study note: the file doubles as a compact spec for ZA slice indexing and tuple alignment rules.
