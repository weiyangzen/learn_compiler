# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/diag.sh

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/diag.sh`
Shell test for MPTCP diagnostic visibility via `ss` and the companion `mptcp_diag` binary: it creates a namespace, launches `mptcp_connect` in listener/client modes, checks counts of MPTCP sockets/listeners/fallbacks/counters, validates dump-by-token and dump-by-subflow output, and stress-tests many simultaneous connections. Dependencies are `mptcp_lib.sh`, `ip`, `ss`, `mptcp_connect`, `mptcp_diag`, and `/proc/net/protocols`; integration is a state-observation regression test around the kernel MPTCP diag interface. Risks: extensive timing loops and sleeps, dependence on `ss` output formats, and feature-dependent skips when not all kernel features are expected. Study note: `chk_msk_info()` specifically validates monotonic “last_*” timing fields rather than just presence.
