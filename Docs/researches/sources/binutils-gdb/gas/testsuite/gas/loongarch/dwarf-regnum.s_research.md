# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/dwarf-regnum.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/dwarf-regnum.s`
Purpose: exhaustive CFI register-name acceptance test for LoongArch. Important symbols/config: `.cfi_startproc`, `.cfi_offset` using raw DWARF numbers, `$r*`, ABI aliases (`$ra`, `$sp`, `$a0`, etc.), bare names without `$`, and FPR/FCC aliases. Dependencies/integration: verifies mapping from assembler register syntax to DWARF register numbers for unwind info. Risks/study notes: the file is long because it is systematic; treat it as a register-name compatibility matrix.
