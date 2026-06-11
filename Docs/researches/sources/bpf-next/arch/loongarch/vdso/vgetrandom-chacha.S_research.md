# Research: sources/bpf-next/arch/loongarch/vdso/vgetrandom-chacha.S

Source group: `group-000752-940ba435c1c4`
Grouped report: `Docs/researches/groups/group-000752-940ba435c1c4_research.md`

## `sources/bpf-next/arch/loongarch/vdso/vgetrandom-chacha.S`
- Purpose: arch-specific LoongArch ChaCha20 block generator for vDSO `getrandom`, designed to avoid spilling sensitive state to the stack.
- Important symbols/config: `__arch_chacha20_blocks_nostack`; macro `OP_4REG`; explicit register aliases for the 16-word state, counter halves, and constants; 10 loop iterations implement 20 ChaCha rounds; counter is handled as two 32-bit words.
- Dependencies: LoongArch asm helpers from `asm/asm.h`, `asm/regdef.h`, and `linux/linkage.h` for symbol emission and ABI save/restore macros like `REG_S`, `REG_L`, `PTR_ADDI`, `SZREG`, `STACK_ALIGN`.
- Integration role: low-level backend that produces 64-byte blocks for the higher-level vDSO getrandom path.
- Risks/study notes: the code saves `s0-s9` to the stack, but only to satisfy ABI and explicitly avoids spilling key/counter material. A visible precondition is that `a3` (`nblocks`) must be positive; there is no zero-block guard before entering `.Lblock`, so a zero input would still execute one block and then underflow.
