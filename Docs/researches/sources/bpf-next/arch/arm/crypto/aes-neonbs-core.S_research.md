# Research: sources/bpf-next/arch/arm/crypto/aes-neonbs-core.S

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/crypto/aes-neonbs-core.S`
Purpose: Bit-sliced NEON AES assembly core implementing constant-time-friendly ECB/CBC-decrypt/CTR/XTS operations over 8 blocks at a time.

Important symbols/configuration: Large macro set for bit-slice transforms, S-box/inverse S-box over GF(2^8), MixColumns, key conversion `aesbs_convert_key`, and bulk kernels `aesbs_encrypt8`/`aesbs_decrypt8`. Exported interfaces include `aesbs_ecb_*`, `aesbs_cbc_decrypt`, `aesbs_ctr_encrypt`, and `aesbs_xts_*`.

Dependencies/integration: Called from `aes-neonbs-glue.c`; consumes a preconverted bit-sliced round-key layout.

Risks/study notes: This is algorithmically dense and register-heavy. CBC encryption is intentionally absent here and handled in C fallback form. XTS and CTR use computed-goto style block-count handling and special tail permutations, so boundary conditions are a primary study point.
