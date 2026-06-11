# Research: sources/bpf-next/arch/x86/crypto/aegis128-aesni-glue.c

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/crypto/aegis128-aesni-glue.c`
Purpose: Linux crypto API AEAD glue for the AEGIS-128 AES-NI/SSE4.1 assembly core.

Important symbols/configuration: local state/context structs (`aegis_block`, `aegis_state`, `aegis_ctx`), assembly prototypes, AAD processing (`crypto_aegis128_aesni_process_ad()`), encrypt/decrypt walker (`crypto_aegis128_aesni_process_crypt()`), key/authsize setters, request path `crypto_aegis128_aesni_crypt()`, and registered algorithm descriptor `crypto_aegis128_aesni_alg`.

Dependencies: crypto AEAD/skcipher/scatterwalk internals, kernel FPU API, x86 CPU feature checks, and the assembly symbols above.

Integration role: exposes the low-level AEGIS implementation as kernel AEAD algorithm names `aegis128` / `aegis128-aesni`.

Risks: FPU begin/end must bracket all SIMD usage correctly across walker steps. Decryption verifies authenticity by XOR-accumulating the computed tag into the received tag buffer and comparing against zero; correctness depends on the assembly finalizer’s contract.

Study notes: the C side is thin; most interesting logic is scatterlist handling and the split between associated-data absorption, payload transform, and final tag generation.
