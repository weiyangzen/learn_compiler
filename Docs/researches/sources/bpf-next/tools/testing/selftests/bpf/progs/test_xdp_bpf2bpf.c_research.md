# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_bpf2bpf.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_bpf2bpf.c`
- Purpose/integration: BPF-to-BPF/XDP trampoline test using `fentry/FUNC` and `fexit/FUNC` placeholders over an XDP function with `xdp_buff`-style arguments.
- Key symbols/deps/risks: local CO-RE structs `net_device`, `xdp_rxq_info`, `xdp_buff`, perf event array `perf_buf_map`, and globals `test_result_fentry/fexit`. `trace_on_entry()` emits `meta` through `bpf_xdp_output()`, and both section names depend on external symbol substitution by the test harness.
