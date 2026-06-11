# Research: sources/bpf-next/lib/crypto/riscv/poly1305-riscv.pl

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/riscv/poly1305-riscv.pl`
Cryptogams-style generator for RISC-V Poly1305 with separate 64-bit and 32-bit paths, CHERI-aware instruction rewriting, and emitted symbols `poly1305_init`, `poly1305_blocks`, and `poly1305_emit`. Important configuration knobs are `__riscv_misaligned_fast`, `__CHERI_PURE_CAPABILITY__`, and xlen-specific macros; risks are endian/alignment correctness, mixed carry logic across xlen variants, and the extra text-rewrite layer that mutates opcodes/register classes at emit time.
