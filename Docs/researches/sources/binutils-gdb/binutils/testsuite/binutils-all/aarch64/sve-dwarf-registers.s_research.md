# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/sve-dwarf-registers.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/sve-dwarf-registers.s`
Purpose: tiny testcase for DWARF CFI register-number handling with AArch64 SVE. It uses register number `96` in CFA directives.

Important symbols/configuration: `.arch armv8-a+sve`, `.cfi_def_cfa_register 96`, `.cfi_adjust_cfa_offset 5`, `.cfi_restore 96`. There is no actual instruction stream, only CFI markup.

Integration role: checks assembler and debug consumers accept SVE DWARF register numbers beyond the classic GPR/FPR range. Useful for frame decoding/output tests.

Risks/study notes: correctness hinges on register-number mapping tables, not execution semantics.
