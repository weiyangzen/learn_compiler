# Research: sources/binutils-gdb/gas/testsuite/gas/i386/vgather-check.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/vgather-check.s`
Intentional gather misuse corpus covering dest/index aliasing and AVX-512 gather index-width constraints; labels `vgather` and `avx512vgather` separate classic and masked forms; role is operand-consistency checker coverage; risk is VSIB validation accepting self-conflicting register selections.
