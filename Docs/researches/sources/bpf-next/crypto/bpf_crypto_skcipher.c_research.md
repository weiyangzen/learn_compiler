# Research: sources/bpf-next/crypto/bpf_crypto_skcipher.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/bpf_crypto_skcipher.c`
- Registers BPF-facing symmetric-key cipher support by filling a `struct bpf_crypto_type` named `"skcipher"` with wrappers around the lightweight skcipher API: alloc/free, `has_algo`, `setkey`, encrypt/decrypt, IV/state size, and flags.
- Integration is with the BPF crypto subsystem via `bpf_crypto_register_type()`. Risks/study notes: this is intentionally thin glue with no policy beyond selecting `CRYPTO_ALG_TYPE_LSKCIPHER`, so feature/flag semantics and safety largely depend on the underlying lskcipher algorithms.
