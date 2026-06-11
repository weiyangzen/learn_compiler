# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-addr32-bad.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-addr32-bad.s`
Negative test for invalid 32-bit-addressing combinations in 64-bit mode, mixing `lea`, `%eax/%rax`, and symbolic `value`; role is enforcing `addr32` constraints; risk is accepting noncanonical long-mode address forms.
