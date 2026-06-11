# Research: sources/binutils-gdb/gas/testsuite/gas/i386/relax-3.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/relax-3.s`
Tests how symbol binding/visibility affect jump relaxation and relocation choice using `local`, `hidden_def`, `global_def`, `@PLT`, weak/hidden definitions and undefs; depends on ELF symbol attributes like `.global`, `.hidden`, `.weak`; role is assembler/linker integration for direct vs PLT-capable branches; risk is hidden-weak edge cases.
