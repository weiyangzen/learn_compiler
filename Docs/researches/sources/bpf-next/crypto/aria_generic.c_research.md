# Research: sources/bpf-next/crypto/aria_generic.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/aria_generic.c`
- Purpose: generic Crypto API implementation of the ARIA block cipher, including key expansion, inverse key derivation, block encrypt/decrypt, and module registration.
- Important symbols: `key_rc[]` supplies key schedule constants; `aria_set_encrypt_key()` derives `enc_key`, `aria_set_decrypt_key()` derives `dec_key`, and `aria_set_key()` validates 16/24/32-byte keys while setting `ctx->rounds = (key_len + 32) / 4`.
- Dependencies/integration: leans on `<crypto/aria.h>` for S-boxes/macros/helpers such as `aria_gsrk`, `aria_subst_diff_*`, `aria_m`, and `aria_add_round_key`; exported `aria_set_key()`, `aria_encrypt()`, and `aria_decrypt()` allow reuse outside this file.
- Risks: like other table/S-box software ciphers, secret-dependent memory access patterns may be side-channel relevant; the code assumes helper definitions from `crypto/aria.h` are ABI-compatible with the layout assertions in `aria_set_key()`.
- Study notes: encryption and decryption share `__aria_crypt()` with different round-key arrays; final round uses byte-wise table composition rather than the main alternating odd/even substitution-diffusion loop.
