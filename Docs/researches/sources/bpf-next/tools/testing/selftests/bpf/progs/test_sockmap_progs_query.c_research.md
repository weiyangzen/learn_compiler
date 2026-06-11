# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_progs_query.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_progs_query.c`
- Purpose/integration: tiny object for program-query tests with one `sk_skb` and one `sk_msg` verdict program attached to a one-entry sockmap.
- Key symbols/deps/risks: both programs always return `SK_PASS`; value is in section/type presence rather than packet logic.
