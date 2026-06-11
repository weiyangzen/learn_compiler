# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_context_test_run.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_context_test_run.c`
- Purpose/integration: tiny XDP context test for metadata handling under `bpf_prog_test_run`.
- Key symbols/deps/risks: reads a `__u32` from `data_meta`, verifies it sits before `data`, then calls `bpf_xdp_adjust_meta(xdp, 4)` and returns the original metadata value. The return code is effectively user-controlled via injected metadata.
