# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-lut.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-lut.s`
- Purpose: positive test for valid `luti2` / `luti4` instructions.
- Important symbols/configuration: covers `.16b` and `.8h` forms, tuple sizes of one vs two vectors, index extremes, and register extremes.
- Dependencies: same LUTI parser support as the illegal companion file.
- Integration role: confirms accepted shapes and tuple arity for both instructions.
- Risks: no raw encoding probes; purely mnemonic acceptance coverage.
- Study notes: the file is small but clarifies the legal tuple/register/index combinations.
