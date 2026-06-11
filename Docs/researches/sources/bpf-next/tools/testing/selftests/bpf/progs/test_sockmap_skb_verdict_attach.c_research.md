# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_skb_verdict_attach.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_skb_verdict_attach.c`
- Purpose/integration: minimal attach test for the `sk_skb/verdict` section spelling.
- Key symbols/deps/risks: one small sockmap and one program returning `SK_DROP`; it is a loader/attachability probe, not a data-path test.
