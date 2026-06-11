# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-modified-immediate.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-modified-immediate.s`
- Purpose: positive test for AdvSIMD modified-immediate integer forms other than `movi`/`fmov`.
- Important symbols/configuration: covers `orr`, `mvni`, and `bic` with lane sizes `.4h`, `.8h`, `.2s`, `.4s`, shifts `lsl` and `msl`, and immediate edge values `0`, `31`, `255`.
- Dependencies: immediate encoding rules for AdvSIMD modified-immediate class.
- Integration role: verifies assembler acceptance and immediate-form selection across legal shift placements.
- Risks: comments note that related instructions are tested elsewhere, so this file is partial by design.
- Study notes: useful for seeing which shift amounts are legal for each shape.
