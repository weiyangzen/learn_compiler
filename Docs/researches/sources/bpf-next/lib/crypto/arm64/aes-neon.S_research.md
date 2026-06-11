# Research: sources/bpf-next/lib/crypto/arm64/aes-neon.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/aes-neon.S`
- Purpose: ARM64 NEON AES implementation without using AES crypto instructions.
- Important symbols: `prepare`, `sub_bytes`, `mix_columns`, and their 4x variants; `enc_prepare` and `dec_prepare` preload S-box tables and ShiftRows permutations; includes `aes-modes.S`.
- Dependencies/config: depends on external S-box symbols `crypto_aes_sbox` and `crypto_aes_inv_sbox`; uses PMULL for `mul_by_x2`; requires NEON but not AES instructions.
- Integration role: vectorized fallback backend for AES modes when ASIMD is available but AES instructions are not.
- Risks: table-based SubBytes in registers is less opaque than scalar tables but still more complex than hardware AES. XTS integration has a special branch for callers from the neon-bs driver.
- Study notes: unlike the CE version, this file implements the full AES round structure explicitly: AddRoundKey, ShiftRows, SubBytes, MixColumns.
