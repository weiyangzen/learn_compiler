# Research: sources/bpf-next/arch/arm64/crypto/sm4-neon-core.S

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/sm4-neon-core.S`
- Purpose: NEON-only SM4 backend that implements ECB, CBC decrypt, and CTR without the SM4 architectural extension, using table lookups against `crypto_sm4_sbox`.
- Important symbols: `SM4_PREPARE`, transpose/rotate macros, `ROUND4`/`ROUND8`, `sm4_neon_crypt`, `sm4_neon_cbc_dec`, `sm4_neon_ctr_crypt`. Dependencies are the S-box symbol and standard assembler helpers. Risks/study notes: register transposition is the core trick for parallel block processing; CBC encrypt is absent here and handled in C with scalar `sm4_crypt_block`, so mode coverage is intentionally asymmetric.
