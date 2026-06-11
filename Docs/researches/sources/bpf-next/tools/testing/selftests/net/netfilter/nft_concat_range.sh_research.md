# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_concat_range.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_concat_range.sh`
Purpose: large nftables selftest suite for concatenated ranged sets, covering reported bugs, correctness, concurrency, timeout handling, and optional performance benchmarks. Important structure is the table-driven `TYPE_*` metadata, shared `set_template`, dynamic packet generators (`send_*`, `flood_*`, `perf_*`), and per-suite drivers like `test_correctness`, `test_concurrency`, and bug-specific regressions. Dependencies: `nft`, namespaces, assorted optional tools (`sendip`, `socat`, `bash`, `iperf3`, `netperf`, `ping`, pktgen). Risks/study notes: very stateful and meta-programmed with `eval`; correctness depends on generated traffic and many optional tool paths, so it doubles as both regression suite and feature/performance lab.
