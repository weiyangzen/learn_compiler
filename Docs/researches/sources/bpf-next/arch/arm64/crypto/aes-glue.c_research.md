# Research: sources/bpf-next/arch/arm64/crypto/aes-glue.c

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/crypto/aes-glue.c`
Purpose: shared skcipher glue for arm64 AES implementations, instantiated once for Crypto Extensions and once for NEON. It registers ECB/CBC/CTR/XCTR/XTS plus CTS-CBC and ESSIV-CBC-SHA256, and bridges Linux skcipher requests to low-level AES routines.

Important symbols/configuration: variant selection via `USE_V8_CRYPTO_EXTENSIONS` sets `MODE`, `PRIO`, `aes_*` backend symbol aliases, module description, and CE runtime gating. Core pieces are `skcipher_aes_setkey()`, `xts_set_key()`, `essiv_cbc_set_key()`, mode-specific encrypt/decrypt walkers, `aes_algs[]`, `aes_init()`, and `aes_exit()`. It uses `scoped_ksimd()`, scatterwalk/skcipher walking, `xts_verify_key()`, and `sha256()` to derive ESSIV salt material.

Integration role: this is the central arm64 AES registration layer used by both `aes-glue-ce.c` and `aes-glue-neon.c`. Risks/study notes: the hard parts are split-request handling for CTS/XTS tails, partial-block handling for CTR/XCTR, and keeping feature/priority behavior consistent between CE and NEON builds. The conditional module aliases also matter: when bit-sliced AES is enabled, some aliases are withheld from the NEON block implementation to avoid algorithm registration conflicts.
