# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/pmove.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/pmove.s`
Checks 68030/68851 `pmove` forms for MMU/control registers `%psr`, `%pcsr`, `%bad0`, and `%bad1`, in both register-to-memory and memory-to-register directions. Its dependency is the m68k coprocessor/MMU special-register table. Risk is mostly mnemonic/register-name coverage rather than relocation logic.
