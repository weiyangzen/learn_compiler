# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/crypto_sanity.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/crypto_sanity.c`
Purpose: packet-oriented sanity test for crypto encrypt/decrypt on 16-byte IPv6/UDP payloads, including undersized-destination failure checks. Key symbols are config globals `key`, `udp_test_port`, `authsize`, `key_len`, `algo`, outputs `dst`, `dst_bad`, `status`, helper `skb_dynptr_validate()`, and programs `skb_crypto_setup()`, `decrypt_sanity()`, `encrypt_sanity()`; dependencies are dynptr helpers, IPv6/UDP parsing, and crypto kfuncs, while risks are linear-data assumptions and global destination buffers instead of per-CPU storage.
