# Research: sources/binutils-gdb/gas/testsuite/gas/i386/reloc16.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/reloc16.s`
Runs `@plt` references in `.code16` via `call`, `jz`, and `jmp`; label `plt` anchors the file; role is ensuring 16-bit mode still emits the expected PLT relocations and branch forms; risk is unusual PLT usage in non-32-bit code.
