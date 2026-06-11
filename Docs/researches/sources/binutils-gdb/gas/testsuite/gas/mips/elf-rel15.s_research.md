# Research: sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel15.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel15.s`
Tiny GP-relocation/prologue interaction test using `lui %hi(%neg(%gp_rel(foo)))` followed by stack adjustment. It likely checks that GP-related fixups coexist with following instruction fragments without misassociation.
