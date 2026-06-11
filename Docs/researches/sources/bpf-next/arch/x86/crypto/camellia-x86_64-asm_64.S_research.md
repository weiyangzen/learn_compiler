# Research: sources/bpf-next/arch/x86/crypto/camellia-x86_64-asm_64.S

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/camellia-x86_64-asm_64.S`
Purpose: Scalar and 2-way x86-64 assembly implementation of Camellia block encrypt/decrypt.

Important symbols/configuration: External S-box tables `camellia_sp*` are consumed by `roundsm`/`roundsm2`. Public entries are `__camellia_enc_blk`, `camellia_dec_blk`, `__camellia_enc_blk_2way`, `camellia_dec_blk_2way`. The scalar encrypt entry accepts a `bool xor` flag in `%rcx`, enabling xor-on-write for CBC-style use. `key_length(CTX)` decides whether 24 or 32 subkeys are active.

Dependencies: Linux linkage/CFI macros, the `camellia_ctx` layout, and the S-box arrays defined in C.

Integration role: Baseline optimized engine and fallback below the AES-NI vectorized Camellia implementations. The 2-way path is also reused by CBC helpers in C glue.

Risks: The code mixes endian conversions, 64-bit rotates, and split 128-bit state in GPR pairs; maintenance is non-trivial. The same symbol family implements both plain write and xor-write behavior, so callers must pass the right flag.

Study notes: `enc_inpack`/`enc_outunpack` and their decrypt counterparts are the cleanest place to understand block layout. The 2-way path is structurally duplicated rather than abstracted.
