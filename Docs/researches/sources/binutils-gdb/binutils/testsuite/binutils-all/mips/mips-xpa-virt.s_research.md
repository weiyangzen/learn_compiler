# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips-xpa-virt.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips-xpa-virt.s`
Purpose: MIPS CP0 instruction availability test under XPA and virtualization modes. Key symbols/config: `.set mips64r5`, `.set xpa`, `.set virt`, then `mfc0`, `mfhc0`, `mfgc0`, `mfhgc0`. Integration: verifies assembler/disassembler support for virtualization-related CP0 access mnemonics. Risks/study: capability is driven entirely by the `.set` configuration.
