# Research: sources/bpf-next/crypto/aegis.h

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/aegis.h`
Common AEGIS definitions shared by generic and SIMD code. It defines `union aegis_block`, alignment helpers, the external SIMD capability functions, and a software AES round helper built on `aes_enc_tab`.

Important symbols: `AEGIS_BLOCK_SIZE`, `AEGIS_ALIGNED()`, `crypto_aegis_block_xor()`, `crypto_aegis_block_and()`, and `crypto_aegis_aesenc()`. `aegis128_have_aes_insn` is exported as a global capability flag.

Dependencies include `<crypto/aes.h>` for the AES tables and Linux bit/alignment helpers. The header is performance-sensitive: helpers are `__always_inline` and operate directly on little-endian word views.

Risks/study notes: `crypto_aegis_aesenc()` depends on the AES table implementation and endian conversions being exact. Alignment assumptions are explicit and used to choose faster block paths in the core implementation.
