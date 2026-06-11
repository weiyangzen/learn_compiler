# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-11-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-11-invalid.s`
Negative cases for SME2 `fmla` ZA-accumulate forms using scalar indexed lanes, scalar broadcast registers, and tuple operands. It deliberately breaks ZA selectors, `vgx2`/`vgx4` usage, tuple length/alignment, lane indices, register bounds, and even token classes (`za[...]` without `.s`, plain `z0`). Integration role is operand-diagnostic coverage for one of the more syntactically dense SME2 instruction families.
