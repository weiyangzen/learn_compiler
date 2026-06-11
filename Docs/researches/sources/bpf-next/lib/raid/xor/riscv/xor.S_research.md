# Research: sources/bpf-next/lib/raid/xor/riscv/xor.S

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/riscv/xor.S`
- RVV assembly kernels `xor_regs_2_` through `xor_regs_5_` that XOR bytes with dynamic vector length via `vsetvli`.
- The loops consume `a0` bytes until zero, updating source/dest pointers by the actual vector length each iteration. Risk: this is byte-granular and flexible, but correctness depends on the surrounding vector-state wrapper and exported symbol ABI.
