# Research: sources/bpf-next/include/crypto/sig.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/sig.h`
Public signature API over `crypto_sig`/`sig_alg`, including allocation/free, keysize/digestsize/maxsize introspection, sign/verify, and public/private key setters. Integration role is a generic signature interface distinct from `akcipher`; risks are optional callbacks (`sign`, `verify`, `set_priv_key`, `digest_size`, `max_size`) and caller assumptions about keys already being loaded.
