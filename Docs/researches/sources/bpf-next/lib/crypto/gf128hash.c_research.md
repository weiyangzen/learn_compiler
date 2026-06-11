# Research: sources/bpf-next/lib/crypto/gf128hash.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/gf128hash.c`
- Purpose: library implementation of GHASH and POLYVAL over GF(2^128), with generic constant-time multiplication and optional arch overrides.
- Important symbols/config: `clmul64()` and fallback `clmul32()` emulate carryless multiplication; `polyval_mul_generic()`, `ghash_blocks_generic()`, `polyval_blocks_generic()`, key/accumulator conversion helpers, exported `ghash_*` and `polyval_*` APIs. `CONFIG_ARCH_SUPPORTS_INT128` and `CONFIG_CRYPTO_LIB_GF128HASH_ARCH` affect implementation choice.
- Dependencies/integration: uses `struct ghash_ctx`/`polyval_ctx`, endian helpers, unaligned access, optional arch header hooks, and `memzero_explicit()` on final.
- Risks/study notes: partial-block handling differs between GHASH and POLYVAL because byte order/layout differs; GHASH buffers bytes reversed into `acc.bytes`. The generic multiplication is designed to avoid table-based timing leakage.
