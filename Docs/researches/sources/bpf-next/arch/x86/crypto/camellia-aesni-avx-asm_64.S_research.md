# Research: sources/bpf-next/arch/x86/crypto/camellia-aesni-avx-asm_64.S

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/camellia-aesni-avx-asm_64.S`
Purpose: 16-way Camellia implementation using AVX + AES-NI, with ECB encrypt/decrypt and CBC decrypt entry points.

Important symbols/configuration: `roundsm16` is the core byte-sliced round macro; it uses AES `vaesenclast` plus pre/post transform tables to emulate Camellia S-boxes. `fls16` implements Camellia FL/FLinv layers on byte-sliced state. Public entries are `camellia_ecb_enc_16way`, `camellia_ecb_dec_16way`, and `camellia_cbc_dec_16way`; shared cores are `__camellia_enc_blk16` / `__camellia_dec_blk16`. `key_length(CTX)` selects 24- vs 32-subkey schedule depth.

Dependencies: Camellia key schedule layout (`key_table`, `key_length`), Linux frame/linkage macros, and embedded transform/shuffle constants.

Integration role: SIMD backend used by AVX glue and as a fallback tier under the AVX2 glue.

Risks: Output order is intentionally permuted and must match `write_output` call sites. CBC decrypt uses temporary stack storage when `dst == src`; aliasing bugs here would be hard to detect. The code depends on complex table-driven AES/Camellia isomorphisms.

Study notes: Read `roundsm16`, then `two_roundsm16`/`enc_rounds16`/`dec_rounds16`; they explain the whole design. FL layers are separate and easier to reason about than the S-box transform.
