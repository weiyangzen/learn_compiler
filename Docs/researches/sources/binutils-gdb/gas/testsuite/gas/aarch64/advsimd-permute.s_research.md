# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-permute.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-permute.s`
- Purpose: positive test for AdvSIMD permute/shuffle/table-lookup instructions.
- Important symbols/configuration: covers `ext`, `uzp1/2`, `trn1/2`, `zip1/2`, `tbl`, `tbx` across legal lane shapes and vector-list sizes 1..4.
- Dependencies: parser for permute instructions, vector tuples, and immediate ranges for `ext`.
- Integration role: broad regression set for structural permute encodings and table lookup tuple syntax.
- Risks: no negative tuple-structure cases here; table operations can be difficult to debug if failures stem from tuple parsing.
- Study notes: `tbl`/`tbx` sections are especially useful for tuple-operand syntax reference.
