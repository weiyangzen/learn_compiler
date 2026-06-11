# Research: sources/binutils-gdb/gas/testsuite/gas/i386/tlspic.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/tlspic.s`
PIC TLS IE model example with GOT setup and both `foo@GOTTPOFF(%ebx)` and `foo@GOTNTPOFF(%ebx)` patterns; `fn` preserves/restores `%ebx`; role is shared-library-style TLS access coverage; risk is differing semantics of address-vs-value sequences.
