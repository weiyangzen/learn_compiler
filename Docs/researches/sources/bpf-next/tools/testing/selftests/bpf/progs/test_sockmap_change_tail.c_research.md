# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_change_tail.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_change_tail.c`
- Purpose/integration: `sk_skb` verdict program for sockmap tests that calls `bpf_skb_change_tail()` to trim, grow, or intentionally error based on first payload byte.
- Key symbols/deps/risks: `sock_map_rx` is only map declared; `change_tail_ret` captures helper return for user space. Uses `bpf_skb_pull_data()` before direct access and hard-caps the error case with `BPF_SKB_MAX_LEN`; assumes the first byte is available after pull.
