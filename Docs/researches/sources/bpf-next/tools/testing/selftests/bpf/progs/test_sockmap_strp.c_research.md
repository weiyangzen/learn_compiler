# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_strp.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_strp.c`
- Purpose/integration: stream parser/verdict selftest that checks normal, pass-through, and partial-parse behavior.
- Key symbols/deps/risks: `verdict_max_size` gates redirect versus `SK_PASS`; `prog_skb_parser_partial` intentionally returns `0` until 4-byte header is present, then returns fixed frame length `10`. This is tightly coupled to the user-space test protocol described in comments.
