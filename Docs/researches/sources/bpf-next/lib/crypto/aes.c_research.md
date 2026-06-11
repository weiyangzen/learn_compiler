# Research: sources/bpf-next/lib/crypto/aes.c

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/aes.c`
Core generic AES implementation plus key schedule APIs, CBC-MAC/CMAC/XCBC-MAC helpers, FIPS self-test, and arch-hook fallback plumbing. Important symbols are the exported lookup tables (`crypto_aes_sbox`, `crypto_aes_inv_sbox`, `aes_enc_tab`, `aes_dec_tab`), `aes_expandkey*`, `aes_prepare*key`, `aes_encrypt/decrypt`, and CMAC/CBC-MAC routines; `CONFIG_CRYPTO_LIB_AES_ARCH` controls whether `aes.h` injects arch-specific hooks or the generic code is used. Dependencies include crypto helpers (`crypto_xor`, unaligned access, FIPS test vectors), optional arch header `aes.h`, and module/static init flow. Main risks are table-based side-channel exposure despite the prefetch hardening, subtle key-schedule indexing in `aes_expandkey_generic`, and MAC-mode correctness around deferred final-block handling.
