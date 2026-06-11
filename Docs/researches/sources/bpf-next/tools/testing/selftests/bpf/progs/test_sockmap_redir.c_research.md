# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_redir.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_redir.c`
- Purpose/integration: generic redirect selftest that shares logic between skb and sk_msg via `_Generic` macros and a single `DEFINE_PROG` template.
- Key symbols/deps/risks: globals `redirect_type` and `redirect_flags` are user-space control knobs; `verdict_map` counts resulting return codes. If `redirect_type` is not sockmap/sockhash, the program synthesizes a verdict from `redirect_type - __MAX_BPF_MAP_TYPE`, so tests can probe invalid-type paths without changing code.
