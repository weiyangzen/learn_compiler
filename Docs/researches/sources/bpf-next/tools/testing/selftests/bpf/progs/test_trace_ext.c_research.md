# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_trace_ext.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_trace_ext.c`
- Purpose/integration: replacement (`freplace`) target used by tracing-extension tests.
- Key symbols/deps/risks: `test_pkt_md_access_new()` writes `skb->len` into global `ext_called`; it is intentionally tiny because the surrounding tests care about extension attachment and subsequent tracing hooks.
