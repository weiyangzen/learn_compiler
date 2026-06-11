# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_trace_ext_tracing.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_trace_ext_tracing.c`
- Purpose/integration: tracing side of the replacement test, attaching `fentry` and `fexit` to `test_pkt_md_access_new`.
- Key symbols/deps/risks: globals `fentry_called` and `fexit_called` capture `skb->len`; section names depend on the replaced symbol existing in another BPF object.
