# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/simult_flows.sh

Source group: `group-004648-ad178ea68de4`
Grouped report: `Docs/researches/groups/group-004648-ad178ea68de4_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/simult_flows.sh`
- Purpose: throughput-oriented selftest for simultaneous MPTCP subflow usage under different bandwidth/delay asymmetries.
- Important symbols/config: three namespaces (`ns1`, `ns2`, `ns3`), optional `tcpdump` capture, dynamic `slack` adjustment for debug kernels, and a larger `MPTCP_LIB_TEST_FORMAT` to fit descriptive scenario names.
- Key mechanics: `setup()` builds a two-path sender (`ns1`) through router `ns2` to receiver `ns3`, enables one extra subflow on `ns1`, and prepares large/small zero-filled files; `run_test()` applies `tc netem` shaping to both paths, computes a runtime budget from file size and aggregate bandwidth, then calls `do_transfer()` in both directions using `./mptcp_connect -j`.
- Dependencies: `mptcp_lib.sh`, `./mptcp_connect`, `ip`, `tc`, `tcpdump`, procfs kallsyms, and namespace routing/forwarding.
- Integration role: complements feature/counter tests with a scheduler/performance smoke test that checks whether aggregated paths actually carry bidirectional data under path asymmetry.
- Risks: performance/timing based; success depends on environment speed, qdisc behavior, and kernel debug instrumentation, which is why one case is explicitly marked flaky and `slack` is auto-inflated for debug-ish kernels.
- Study notes: the rate/delay matrix is the essence here; `do_transfer()` only checks end-to-end file integrity and timeout, not exact per-path byte split, so this is a coarse functional/performance validation rather than a precise scheduler benchmark.
