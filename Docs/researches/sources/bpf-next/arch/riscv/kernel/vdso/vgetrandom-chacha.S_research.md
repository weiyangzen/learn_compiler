# Research: sources/bpf-next/arch/riscv/kernel/vdso/vgetrandom-chacha.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso/vgetrandom-chacha.S`
Stackless ChaCha20 block function for VDSO getrandom support. `__arch_chacha20_blocks_nostack` generates 64-byte blocks from a key and counter, using 32-bit word operations and preserving callee-saved registers by spilling them to the stack.

Important details are the quarter-round macros (`ROTRI`, `OP_4REG`) and the explicit zeroing of sensitive counter/state registers before return. Integration role is cryptographic backend for VDSO `getrandom`. Risk is cryptographic correctness and constant-time expectations; this is performance- and security-sensitive assembly.
