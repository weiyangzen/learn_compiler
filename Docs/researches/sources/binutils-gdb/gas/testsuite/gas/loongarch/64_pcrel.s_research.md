# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/64_pcrel.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/64_pcrel.s`
Purpose: direct relocation test for `R_LARCH_64_PCREL`. Important symbols/config: `nop` followed by `.reloc 0, R_LARCH_64_PCREL, 0`. Dependencies/integration: bypasses mnemonic expansion and asks GAS/BFD to emit a raw relocation entry. Risks/study notes: this is tooling-facing, not ISA-facing.
