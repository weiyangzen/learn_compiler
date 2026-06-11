# Research: sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4a-nofpu.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4a-nofpu.s`
Generated SH opcode coverage source for `sh4a-nofpu`; purpose is to assemble every valid mnemonic for that ISA and no extras. Key symbols are `.text`, label `sh4a_nofpu`, and the instruction corpus split into “introduced” vs inherited ancestors; comments embed encoding templates and architecture gates like `arch_sh4a_nofpu_up`. Dependency/integration is explicit in the header: regenerated from `opcodes/sh-opc.h` via `gas/testsuite/gas/sh/arch/sh-opc-gen-as.pl`, so linker/assembler tests depend on exact opcode tables. Risk/study: manual edits are forbidden, failures usually mean opcode metadata drift rather than test logic bugs.
