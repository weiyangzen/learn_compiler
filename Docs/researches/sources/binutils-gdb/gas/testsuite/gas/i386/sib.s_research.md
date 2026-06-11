# Research: sources/binutils-gdb/gas/testsuite/gas/i386/sib.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/sib.s`
Extensive SIB-addressing test focused on special index `eiz`, all scales, symbolic scale expressions created via `.equ/.equiv/.eqv/.set`, and Intel equivalents; `.allow_index_reg` is important configuration; role is edge-case SIB encoding and expression parsing; risk is mishandling index-bit `100b` and quoted symbol names.
