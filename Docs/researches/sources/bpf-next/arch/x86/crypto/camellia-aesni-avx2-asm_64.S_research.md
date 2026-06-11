# Research: sources/bpf-next/arch/x86/crypto/camellia-aesni-avx2-asm_64.S

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/camellia-aesni-avx2-asm_64.S`
Purpose: 32-way Camellia backend using AVX2 + AES-NI, extending the 16-way byte-sliced design.

Important symbols/configuration: `roundsm32`, `fls32`, `enc_rounds32`, `dec_rounds32`, `__camellia_{enc,dec}_blk32`, and public `camellia_ecb_{enc,dec}_32way`, `camellia_cbc_dec_32way`. It uses `vzeroupper` at public boundaries, broadcasts 64-bit whitening keys with `vpbroadcastq`, and stores 32-byte slices to temporary memory.

Dependencies: Same Camellia context layout and transform tables as the AVX version, widened to YMM registers.

Integration role: High-throughput ECB/CBC-decrypt engine for the AVX2 Camellia glue module.

Risks: CBC decrypt has two temporary-buffer modes depending on `dst == src`; the xor stage uses carefully shifted source offsets and a saved first block in `(%rax)`. As with the AVX version, register/output permutation is subtle and tightly coupled to glue expectations.

Study notes: This file mirrors the AVX version closely, so diffing `roundsm16` vs `roundsm32` is the fastest way to understand the AVX2 scaling.
