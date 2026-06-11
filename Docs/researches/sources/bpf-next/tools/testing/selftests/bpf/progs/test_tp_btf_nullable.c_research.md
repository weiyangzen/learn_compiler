# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tp_btf_nullable.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tp_btf_nullable.c`
- Purpose/integration: positive/negative `tp_btf` nullable-argument verifier test.
- Key symbols/deps/risks: `handle_tp_btf_nullable_bare1` is annotated `__failure` with an expected null-deref message, while `handle_tp_btf_nullable_bare2` performs the required null check. The value is in verifier diagnostics, not runtime output.
