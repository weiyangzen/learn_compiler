# Research: sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh-dsp.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh-dsp.s`
Purpose: generated opcode-coverage source for architecture `sh-dsp`, including all instructions valid on that ISA plus inherited `sh`/`sh2` forms. Important configuration is in the header comments: generated from `opcodes/sh-opc.h` by `sh-opc-gen-as.pl` and should be regenerated if expected instruction sets change. Integration role: linker-side tests can use it as a broad instruction/relocation corpus; more fundamentally it is an assembler/architecture conformance fixture. Risk: do not hand-edit; drift should be fixed by regeneration.
