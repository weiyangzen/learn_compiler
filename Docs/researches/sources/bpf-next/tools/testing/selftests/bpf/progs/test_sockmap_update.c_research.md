# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_update.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_update.c`
- Purpose/integration: TC program that copies a socket looked up from one sockmap into a sockmap and a sockhash, then releases it.
- Key symbols/deps/risks: maps `src`, `dst_sock_map`, `dst_sock_hash`; `copy_sock_map()` uses `bpf_map_lookup_elem()` to get `struct bpf_sock *`, generic `bpf_map_update_elem()` to store it, and `bpf_sk_release()` afterward. Fails closed with `SK_DROP` if either update fails.
