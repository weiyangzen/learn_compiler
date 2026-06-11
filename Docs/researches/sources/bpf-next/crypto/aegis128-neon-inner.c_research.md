# Research: sources/bpf-next/crypto/aegis128-neon-inner.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/aegis128-neon-inner.c`
Low-level ARM/ARM64 NEON implementation of AEGIS-128 primitives. It contains AES-round code, state load/save, partial-block handling, and final tag comparison/emission.

Important symbols: `aegis_aes_round()`, `aegis128_update_neon()`, `preload_sbox()`, and exported entry points `crypto_aegis128_*_neon()`. The code has separate behavior for ARM64 with/without AES instructions and AArch32 helper shims for missing table intrinsics.

Dependencies are arch NEON intrinsics/inline asm, `crypto_aes_sbox`, and the declarations from `aegis-neon.h`. It is tightly coupled to the compiler flags configured in `crypto/Makefile`.

Risks/study notes: this file is highly toolchain- and architecture-sensitive. The partial-block logic uses permutation tables and in-place buffer tricks; it is compact but easy to regress. The ARM64 no-AES-instruction path manually emulates AES round pieces using table lookups and vector ops.
