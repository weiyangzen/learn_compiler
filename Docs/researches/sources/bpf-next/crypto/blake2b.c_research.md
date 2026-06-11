# Research: sources/bpf-next/crypto/blake2b.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/blake2b.c`
- Registers four `shash` algorithms, `blake2b-160/256/384/512`, as thin wrappers over the library functions in `<crypto/blake2b.h>`. `blake2b_tfm_ctx` stores an optional key, `crypto_blake2b_setkey()` enforces `BLAKE2B_KEY_SIZE`, and init/update/final/digest map directly to `blake2b_*()` helpers.
- This is a library-backed Crypto API adapter with optional keyed hashing via `CRYPTO_ALG_OPTIONAL_KEY`. Risks/study notes: there is no explicit key zeroization on tfm teardown, algorithm variants differ only by registered digest size, and correctness relies almost entirely on the underlying generic BLAKE2b implementation.
