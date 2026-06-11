# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips-ase-1.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips-ase-1.s`
Purpose: MIPS ASE enablement test using `.set` directives. Key symbols/config: `.module mips64r2`, `fp=64`, `.set mdmx`, `.set mips3d`, then `add.qh`, `add.ps`, `addr.ps`. Integration: verifies ASE-specific mnemonic acceptance and disassembly. Risks/study: depends on directive order and assembler feature gating.
