# Research: sources/bpf-next/arch/x86/crypto/serpent-avx2-asm_64.S

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/serpent-avx2-asm_64.S`
Purpose: 16-way AVX2/YMM Serpent implementation with ECB encrypt/decrypt and CBC decrypt wrappers.

Important symbols/configuration: internal cores are `__serpent_enc_blk16` and `__serpent_dec_blk16`; exported wrappers are `serpent_ecb_enc_16way`, `serpent_ecb_dec_16way`, and `serpent_cbc_dec_16way`. It mirrors the AVX version’s S-box/linear-transform macro structure, but uses `vpbroadcastd` and YMM registers and emits `vzeroupper` around public entry points.

Dependencies/integration: includes [glue_helper-asm-avx2.S] for 16-way loads/stores/CBC chaining. Glue code chains this with the 8-way AVX implementation for mixed-size workloads.

Risks/study notes: `vzeroupper` is essential here to avoid AVX-SSE transition penalties in mixed call paths. As with the AVX file, decrypt register ordering differs from plaintext ordering and wrappers fix it.
