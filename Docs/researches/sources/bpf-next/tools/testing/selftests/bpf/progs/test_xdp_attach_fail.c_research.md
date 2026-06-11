# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_attach_fail.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_attach_fail.c`
- Purpose/integration: tracepoint-side capture of XDP link attach failure messages.
- Key symbols/deps/risks: perf event array `xdp_errmsg_pb`, custom tracepoint context with `__data_loc`-encoded `msg`, and `tp__xdp__bpf_xdp_link_attach_failed()`. It decodes the dynamic string offset manually, copies it into a fixed struct, and emits it to perf.
