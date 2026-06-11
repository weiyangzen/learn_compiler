# Research: sources/bpf-next/arch/x86/crypto/cast5-avx-x86_64-asm_64.S

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/cast5-avx-x86_64-asm_64.S`
Purpose: 16-way AVX Cast5 backend for ECB encrypt/decrypt and CBC decrypt.

Important symbols/configuration: `__cast5_enc_blk16` / `__cast5_dec_blk16` are the shared 16-block cores; public wrappers are `cast5_ecb_{enc,dec}_16way` and `cast5_cbc_dec_16way`. Round logic is built from `F1_2`, `F2_2`, `F3_2`, which vectorize the arithmetic/rotate portion and then spill lane halves into GPRs for S-box lookups. `rr` in the context controls whether rounds 13-16 are present, matching Cast5’s variable-round configuration.

Dependencies: External S-box tables `cast_s1..cast_s4`, Linux frame/linkage macros, and Cast5 context layout (`km`, `kr`, `rr`).

Integration role: High-throughput Cast5 primitive intended for glue code elsewhere in the tree; this subset only shows the backend itself.

Risks: The hybrid SIMD/GPR lookup design is intricate and register-heavy. Decrypt preloads rotation keys differently (`dec_preload_rkr`) and conditionally skips the initial four rounds if `rr` says the cipher is reduced-round; that branch is easy to misread. CBC decrypt xors with prior ciphertext using a packed shift pattern, so block ordering must stay exact.

Study notes: Start with `round` plus `F_head`/`F_tail`; they show how two blocks are processed per vector lane pair. The `inpack_blocks`/`outunpack_blocks` helpers explain the transposition strategy better than the round macros do.
