# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_do_redirect.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_do_redirect.c`
- Purpose/integration: stateful XDP/TC redirect-path test that tracks packet metadata and distinguishes XDP-recycled versus skb-converted frames.
- Key symbols/deps/risks: `frame_mark` enum, globals `ifindex_out/in`, `expect_dst`, `pkts_seen_*`, mutable `retcode`, and programs `xdp_redirect`, `xdp_count_pkts`, `tc_count_pkts`. `xdp_redirect()` decrements `retcode` over time and rewrites XDP metadata/payload markers, so tests depend on repeated invocations and precise packet recycling behavior.
