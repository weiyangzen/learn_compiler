# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/plt-pic.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/plt-pic.s`
Purpose: PIC assembly function `foo` performing `call fn1@plt` then `jmp fn2@plt`. Integration role is explicit PLT relocation generation under PIC. Study note: tail jump to `fn2@plt` distinguishes call vs jump handling.
