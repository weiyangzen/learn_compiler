# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/crypto_basic.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/crypto_basic.c`
Purpose: minimal crypto-kfunc lifecycle test for create/release and acquire misuse. Key symbols are global `status`, `crypto_release()` and failing `crypto_acquire()` using `struct bpf_crypto_params`; dependencies are `bpf_crypto_ctx_{create,acquire,release}` from `crypto_common.h`, and the negative case intentionally leaks one reference after acquire, so verifier ref-tracking is the primary integration point.
