# Research: sources/bpf-next/lib/crypto/riscv/sha512-riscv64-zvknhb-zvkb.S

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/riscv/sha512-riscv64-zvknhb-zvkb.S`
Vector SHA-512 transform for RISC-V, using LMUL=2 registers, on-the-fly constant loads from `K512`, and `vsha2cl/vsha2ch/vsha2ms` macros over 80 rounds. It depends on `Zvknhb` and `Zvkb`; risk is moderate because the lane permutation and 64-bit schedule pipeline are compact but non-obvious, so state-layout validation is the main study target.
