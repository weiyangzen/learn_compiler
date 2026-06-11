# Research: sources/bpf-next/include/crypto/sha2.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/sha2.h`
Large public SHA-224/256/384/512 and HMAC API header with constants, initial vectors, state structs, shared internal context types (`__sha256_ctx`, `__sha512_ctx`), prepared-key abstractions, and one-shot/incremental entry points. Integration role is both generic consumer API and shared ABI for optimized implementations. Study the typed wrappers over shared internals, plus special APIs like `sha256_finup_2x()` and the zero-message hash exports.
