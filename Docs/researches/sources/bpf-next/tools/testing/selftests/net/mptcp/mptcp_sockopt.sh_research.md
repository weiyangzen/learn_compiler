# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_sockopt.sh

Source group: `group-004648-ad178ea68de4`
Grouped report: `Docs/researches/groups/group-004648-ad178ea68de4_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_sockopt.sh`
- Purpose: shell harness for three related checks: marked-subflow transfers, `mptcp_sockopt` ABI tests, and `mptcp_inq` TCP_INQ tests.
- Important symbols/config: namespace trio `ns1/ns2/ns_sbox`, per-family `iptables`/`ip6tables` filtering, fixed port `12001`, and `-i` backend switch via `mptcp_lib_set_ip_mptcp`.
- Key mechanics: `init()` creates four veth pairs between `ns1`/`ns2`, seeds both sides with signal endpoints and high PM limits, and installs mark-based OUTPUT rules that drop unmarked TCP packets; `do_transfer()` runs `./mptcp_connect` with `-M` marks and optional `TCPINQ` cmsgs, checks file integrity, then ensures all expected packets carried the mark by inspecting iptables counters.
- Dependencies: `mptcp_lib.sh`, `./mptcp_connect`, `./mptcp_sockopt`, `./mptcp_inq`, `ip`, `iptables`, `ip6tables`, kernel MPTCP/TCP_INQ support, and namespace setup helpers.
- Integration role: narrower than `mptcp_join.sh`; it packages socket-option and ancillary-data validation with a simpler multi-address transfer environment.
- Risks: relies on iptables OUTPUT counter formatting, mark propagation through `mptcp_connect`, and kallsyms symbol presence (`mptcp_diag_fill_info$`, `mptcp_ioctl$`) to decide whether tests are meaningful.
- Study notes: `add_mark_rules()` explains the policy being tested: every MPTCP-originated TCP packet should be explicitly marked; `do_tcpinq_tests()` mixes TCP and MPTCP endpoints to probe feature plumbing rather than only pure-MPTCP traffic.
