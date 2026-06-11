# Research: sources/bpf-next/lib/raid/xor/riscv/xor-glue.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/riscv/xor-glue.c`
- RISC-V vector glue: `DO_XOR_BLOCKS(vector_inner, xor_regs_*_)` turns assembly entrypoints into the generic `xor_gen_vector_inner()` dispatcher, then wraps it with `kernel_vector_begin/end`.
- `xor_block_rvv` is the integration object exposed to arch init. Study note: the actual RVV math is entirely in `xor.S`.
