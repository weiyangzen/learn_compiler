# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_pass_prog.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_pass_prog.c`
- Purpose/integration: simple pass-through sockmap suite used for attach/query tests, plus one ingress redirect case and a clone marker.
- Key symbols/deps/risks: `prog_skb_verdict_clone` sets `clone_called`, `prog_skb_verdict_ingress` redirects to key `1` with `BPF_F_INGRESS`, and parser variants either return `SK_PASS` or `skb->len`. Very little validation; behavior depends almost entirely on attach context.
