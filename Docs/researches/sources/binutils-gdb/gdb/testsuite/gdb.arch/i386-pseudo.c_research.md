# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-pseudo.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-pseudo.c`
Purpose: register alias/pseudo-register test for i386 byte/word register manipulation. It loads `eax`..`edx` from `data`, hits a `nop` breakpoint while those registers are forced live via output constraints, then writes them back and prints `"Bye!"`. Dependencies are inline asm and `puts`; integration role is to verify GDB can inspect and modify subregister views without compiler interference. Risk/study note: the unusual asm constraints are essential to keep compilers from reusing the tested registers.
