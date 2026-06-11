# Research: sources/bpf-next/arch/x86/crypto/blowfish-x86_64-asm_64.S

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/blowfish-x86_64-asm_64.S`
Purpose: x86-64 assembly implementation of Blowfish for single-block and 4-way parallel operation.

Important symbols/configuration: Context offsets `p`, `s0..s3` describe the Blowfish key schedule layout. `blowfish_enc_blk` and `blowfish_dec_blk` are scalar entry points. `blowfish_enc_blk_4way` and `__blowfish_dec_blk_4way` process four 64-bit blocks in parallel; the decrypt variant optionally performs CBC xor depending on `%rcx`.

Dependencies: Linux linkage macros and the in-memory `struct bf_ctx` layout from generic Blowfish code.

Integration role: Provides the hot encryption/decryption primitives used by the C glue for cipher, ECB, and CBC modes.

Risks: Scalar code preserves `%r12` manually; 4-way code saves `%rbx/%r12/%rcx/%rdx` explicitly, so calling-convention mistakes would be catastrophic. The 4-way CBC path relies on original ciphertext still being available on the stack and in memory.

Study notes: `F()`/`F4()` show the endian/byte extraction pattern clearly. The 4-way implementation is not SIMD; it exploits instruction-level parallelism across general-purpose registers.
