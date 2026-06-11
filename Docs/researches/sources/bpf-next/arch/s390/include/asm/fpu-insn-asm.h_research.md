# Research: sources/bpf-next/arch/s390/include/asm/fpu-insn-asm.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/fpu-insn-asm.h`
Purpose/role: assembler macro library for floating-point/vector instruction encodings, especially useful with older binutils that may lack mnemonics. It defines register-number extraction macros (`GR_NUM`, `VX_NUM`, `RXB`, `MRXB*`) and many vector instruction emitters (`VL`, `VST`, `VPERM`, `VGFM*`, etc.).

Dependencies/integration: included by `fpu-insn.h` and usable from raw assembly sources. Risks/study notes: the macros manually assemble RXB and opcode fields, so correctness depends on exact operand-to-bit mapping; this file is effectively binary-tooling support, not just syntactic sugar.
