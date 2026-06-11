# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kfree_skb.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kfree_skb.c`
Purpose: validates raw tracepoint/fentry/fexit instrumentation around `kfree_skb`, including copied skb metadata and callback buffer contents. Important symbols are `struct meta`, global `cb`, `on_sample()`, perf-buffer setup on `perf_buf_map`, and two BSS booleans read from the internal `bss` map. Dependencies: `kfree_skb.skel.h`, an external `test_pkt_access.bpf.o`, perf buffer API, and `pkt_v6`. Risks/study notes: explicitly marked serial due to kernel-panic issues in parallel mode; sample-size and loopback-ifindex checks make it sensitive to stray events.
