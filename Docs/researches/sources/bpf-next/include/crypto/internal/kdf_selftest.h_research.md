# Research: sources/bpf-next/include/crypto/internal/kdf_selftest.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/kdf_selftest.h`
Self-test helper for KDF implementations using a shash backend. `kdf_testvec` describes test inputs, and `kdf_test()` allocates a `crypto_shash`, calls provided setkey/generate callbacks, compares output, and logs failures. Risk/study point: allocation failure is collapsed to `-ENOMEM` even for `crypto_alloc_shash()` errors, so this is a simple harness rather than a rich diagnostics layer.
