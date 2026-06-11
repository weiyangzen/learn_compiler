# Research: sources/bpf-next/lib/crypto/arm64/aes-ce.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/aes-ce.S`
- Purpose: ARM64 AES mode implementation using AES Crypto Extension instructions plus the shared mode wrapper include.
- Important symbols: `load_round_keys`, `round_Nx`, `do_block_Nx`, and the `encrypt_block*`/`decrypt_block*` macro families; `MAX_STRIDE` is set to 5 before including `aes-modes.S`.
- Dependencies/config: requires `.arch armv8-a+crypto`; depends on `aes-modes.S` for ECB/CBC/CTR/XTS/etc. entry points.
- Integration role: supplies the CE-backed implementation of the common AES mode API by defining the block-operation macros that `aes-modes.S` expects.
- Risks: all mode behavior here is indirect through macros; mistakes in register conventions propagate into many exported functions. The preload scheme assumes the round-key schedule format from `aes_expandkey_arm64()`.
- Study notes: read this file as a macro contract for `aes-modes.S`, not as standalone functions.
