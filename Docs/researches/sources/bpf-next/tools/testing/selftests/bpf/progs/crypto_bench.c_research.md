# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/crypto_bench.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/crypto_bench.c`
Purpose: setup plus TC datapath benchmark for repeated crypto encrypt/decrypt through a stored crypto context. Important state is volatile `len`, configurable `cipher`, `key_len`, `authsize`, output `dst`, `hits`, `status`, with entrypoints `crypto_setup()`, `crypto_encrypt()`, `crypto_decrypt()`; it depends on `crypto_common.h`, dynptr helpers, and stored `__kptr` context, and risks are shared-global output/state races and absence of per-packet validation beyond status/hit counters.
