# Research: sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldrs-encoding-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldrs-encoding-bad.s`
Purpose: negative range test for LDRD/STRD/LDRH/STRH/LDRSH/LDRSB group relocations. Important symbols/config: legal reloc classes but illegal `±256` addends. Dependencies: 8-bit magnitude limit enforcement for halfword/doubleword forms. Integration role: complements LDR bad file for narrower-offset instructions. Risks/study: local and external cases both covered.
