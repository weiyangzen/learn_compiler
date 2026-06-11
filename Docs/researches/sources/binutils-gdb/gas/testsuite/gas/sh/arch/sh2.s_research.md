# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2.s

Source group: `group-000265-0464e8f3d6a5`
Grouped report: `Docs/researches/groups/group-000265-0464e8f3d6a5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2.s`
- Purpose: generated GAS acceptance test for the `sh2` ISA subset. It enumerates every instruction that should assemble for SH-2, split between SH-2 additions and inherited SH baseline instructions.
- Important symbols/configuration: `.section .text`, entry label `sh2:`, and inline opcode metadata comments showing operand classes like `A_REG_N`, `A_BDISP8`, encoding fragments like `HEX_*`, and architecture gates such as `arch_sh2_up` / `arch_sh_up`. `.align 2` is used before PC-relative longword forms (`mov.l @(8,PC),r4`, `mova`).
- Dependencies/integration role: generated from `gas/testsuite/gas/sh/arch/sh-opc-gen-as.pl` using opcode definitions from `opcodes/sh-opc.h`; this file is part of the SH assembler testsuite and serves as a profile whitelist for accepted mnemonics/operand forms.
- Risks/study notes: comments show alias pairs like `bt.s` and `bt/s`, `bf.s` and `bf/s`, so the test also locks in accepted spelling variants. Because this is positive-only coverage, profile leakage is caught by “too many instructions” changes only if regenerated/compared correctly.
