# Research: sources/bpf-next/lib/crypto/powerpc/aes-spe-keys.S

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/powerpc/aes-spe-keys.S`
Purpose: PowerPC SPE AES key expansion and decryption-key derivation. Important symbols: `_GLOBAL(ppc_expand_key_128)`, `_192`, `_256`, and `ppc_generate_decrypt_key`; helper macros `LS_BOX` and `GF8_MUL` implement SubWord/RotWord/Rcon and finite-field transforms. Dependencies/integration: uses AES tables (`PPC_AES_4K_ENCTAB`) and is called from `aes_preparekey_arch()` in `aes.h`. Risks/study notes: stack/register cleanup explicitly zeroes temporaries, which is good to verify when auditing key handling; each key size has its own expansion loop structure.
