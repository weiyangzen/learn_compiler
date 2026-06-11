# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/imm_ins_label-fail.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/imm_ins_label-fail.s`
Purpose: negative test for label use where only absolute immediates are valid. Important symbols/config: `Label:` fed to `li.w` and `addi.w`. Dependencies/integration: checks relocation-vs-immediate discrimination in the parser/assembler. Risks/study notes: this guards against silently creating relocations for instructions that should reject them.
