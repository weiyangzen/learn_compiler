# Research: sources/bpf-next/arch/x86/crypto/twofish-i586-asm_32.S

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/twofish-i586-asm_32.S`
Purpose: classic 32-bit scalar assembly Twofish encrypt/decrypt block implementation.

Important symbols/configuration: exports `twofish_enc_blk` and `twofish_dec_blk`. Macros encode input/output whitening and per-round table lookups over context offsets `s0..s3`, `w`, `k`; encryption and decryption each run 16 rounds with special last-round handling.

Dependencies/integration: paired with [twofish_glue.c] for the base `twofish-asm` cipher and also declared in [twofish.h] for higher-level mode glue. Uses stack-based cdecl-like parameter offsets.

Risks/study notes: return value is hardcoded to `1`, which matters only if callers expect this legacy ABI. This is the scalar fallback foundation for the parallel variants.
