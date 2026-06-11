# Research: sources/bpf-next/crypto/aes.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/aes.c`
Registers the generic AES block cipher transform plus optional AES-based MAC shash algorithms backed by helper libraries. The visible code is a wrapper layer, not a standalone AES implementation.

Important symbols: `crypto_aes_setkey()`, `crypto_aes_encrypt()/decrypt()`, `alg` (the `crypto_alg` for `"aes"` / `"aes-lib"`), and `mac_algs[]` for `cmac(aes)`, `xcbc(aes)`, and `cbcmac(aes)` behind `IS_ENABLED()` guards.

Dependencies include `crypto/aes.h`, `crypto/aes-cbc-macs.h`, `crypto/internal/hash.h`, and library helpers like `aes_preparekey()`, `aes_cmac_*()`, and `aes_xcbcmac_preparekey()`. The file’s behavior is shaped by build-time config for CMAC/XCBC/CCM.

Integration role: provides the generic AES backend many other templates/modes can bind to, and also exposes MAC variants as shash algorithms.

Risks/study notes: the file assumes library key/context alignment constraints with `static_assert`. Registration order matters: the block cipher is registered first, then shashes; failure unwinds both. The copyright year is 2026 in this prompt, which is notable for repository chronology but not functionally relevant.
