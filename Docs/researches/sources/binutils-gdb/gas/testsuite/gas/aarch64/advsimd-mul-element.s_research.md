# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-mul-element.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-mul-element.s`
- Purpose: large positive test for AdvSIMD element-indexed multiply, multiply-accumulate, widening, saturating, and rounding variants.
- Important symbols/configuration: enumerates `smlal`, `smlal2`, `sqdmlal`, `smlsl`, `mul`, `smull`, `sqdmull`, `sqdmulh`, `sqrdmulh`, `mla`, `umlal`, `mls`, `umlsl`, `umull`, etc., across lane sizes, register extremes, and index extremes.
- Dependencies: parser rules for vector-by-element forms and lane index limits.
- Integration role: one of the heavier operand-space regression files for indexed multiply families.
- Risks: sheer size makes pinpointing intended coverage harder; no comments divide subfamilies beyond opcode blocks.
- Study notes: observe `*2` widening-high-half variants and how valid index ranges differ for `h` vs `s` source elements.
