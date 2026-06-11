# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/stub-dynsym-1.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/stub-dynsym-1.s`
Macro-generated exported symbol storm from `base_syms` to `dynsym`, then one `%call16(foo)` load. Purpose is stressing dynsym/stub sizing with many exported symbols. Depends on preprocessor-time values `dynsym/base_syms`.
