# Research: sources/bpf-next/lib/crypto/riscv/sm3-riscv64-zvksh-zvkb.S

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/riscv/sm3-riscv64-zvksh-zvkb.S`
RISC-V vector SM3 backend `sm3_transform_zvksh_zvkb`, using `vsm3c` and `vsm3me` over 8-round chunks while keeping the whole state in LMUL=2 vectors. Dependencies are `Zvksh` and `Zvkb`; key study notes are the alternating `W0/W1` schedule evolution and final XOR with previous state, with low algorithmic risk given the direct use of dedicated SM3 instructions.
