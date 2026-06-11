# Research: sources/bpf-next/arch/arm64/crypto/aes-neonbs-core.S

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/aes-neonbs-core.S`
- Purpose: ARM64 NEON bit-sliced AES implementation for 8-way parallel ECB/CBC-decrypt/CTR/XTS paths plus key conversion. It depends on `linux/linkage.h`, `linux/cfi_types.h`, and `asm/assembler.h`, and exposes assembly entry points consumed by the glue layer.
- Important symbols: macro stack is the core design: `sbox`/`inv_sbox`, `bitslice`, `mix_cols`/`inv_mix_cols`, `enc_next_rk`/`dec_next_rk`, and per-mode helpers like `__ecb_crypt`, `__xts_crypt`, `next_ctr`. Constants `M0*`, `SR*`, `ISR*` drive byte permutations. Risks/study notes: heavy register reuse and lane reordering make correctness fragile; CBC encrypt intentionally falls back elsewhere, while CTR/XTS/CBC tails rely on mask/partial-block logic that is easy to misread without following output register orderings (`v0,v1,v4,...`).
