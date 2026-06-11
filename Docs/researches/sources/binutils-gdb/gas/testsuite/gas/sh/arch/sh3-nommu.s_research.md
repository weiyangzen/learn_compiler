# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh3-nommu.s

Source group: `group-000266-33c6b0a9396e`
Grouped report: `Docs/researches/groups/group-000266-33c6b0a9396e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh3-nommu.s`
- Purpose: generated GAS positive test for the `sh3-nommu` ISA subset; it is meant to enumerate every accepted instruction and nothing outside that architecture.
- Important symbols/configuration: `.section .text`, entry label `sh3_nommu:`, and generator comments that encode operand classes, bit patterns, and arch guards such as `arch_sh3_nommu_up`. The file separates `Instructions introduced into sh3-nommu` from inherited sets.
- Dependencies: regenerated from `opcodes/sh-opc.h` via `gas/testsuite/gas/sh/arch/sh-opc-gen-as.pl`; consumed by SH GAS tests that assemble this file under the matching architecture option.
- Integration role: acts as an exhaustive acceptance oracle for SH3-without-MMU control-state instructions like `ldc/stc` of `SSR`, `SPC`, and `Rn_BANK`, plus status ops `clrs` and `sets`.
- Risks and study notes: `.align 2` before PC-relative `mov.l`/`mova` is test-significant; comments expose opcode aliases (`bt.s`/`bt/s`, `bf.s`/`bf/s`, `muls.w`/`muls`) that can affect expected output churn. This file’s main architectural delta is privileged/system-register coverage, not new ALU behavior.
