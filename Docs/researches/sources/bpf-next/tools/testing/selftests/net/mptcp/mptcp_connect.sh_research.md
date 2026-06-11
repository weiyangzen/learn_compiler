# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_connect.sh

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_connect.sh`
Top-level shell orchestrator for end-to-end MPTCP transfer tests across a four-namespace routed topology with optional netem loss/delay/reordering, ethtool feature toggles, captures, TCP fallback variants, checksum mode, peek-mode tests, transparent-proxy tests, MPTFO, and full-disconnect loops. It depends on `mptcp_lib.sh`, `mptcp_connect`, `ip`, `tc`, `ethtool`, `tcpdump`, `nft`, kernel MPTCP sysctls/counters, and many helper functions such as `mptcp_lib_check_transfer()` and `mptcp_lib_nstat_*`; integration role is the main scenario runner for MPTCP data-path coverage. Risks: high flakiness potential from randomized impairment parameters and broad feature matrix, plus heavy dependence on namespace setup, syscall support, and counter interpretation. Study note: `do_transfer()` is the key oracle path, combining file comparison with MPTCP-specific counter checks and fallback detection.
