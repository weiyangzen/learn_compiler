# Research: sources/bpf-next/crypto/compress.h

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/compress.h`
- Local internal header for compression support. It declares `crypto_init_scomp_ops_async()` and `comp_prepare_alg()`, and forward-declares `struct acomp_req` and `struct comp_alg_common` while pulling in `internal.h`.
- Its integration role is ABI/internal build glue for the crypto compression code in this directory. Risks/study notes: no implementation is present here, so this file is mainly useful for mapping cross-file dependencies and the expected initialization surface.
