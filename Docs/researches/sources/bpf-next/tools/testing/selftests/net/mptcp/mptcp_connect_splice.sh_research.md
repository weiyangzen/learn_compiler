# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_connect_splice.sh

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_connect_splice.sh`
Wrapper around `mptcp_connect.sh` forcing `-m splice`, selecting the splice-based transfer path in the native helper. Integration and dependencies match the other wrappers. Risks are inherited, with added dependence on splice semantics and pipe setup in the helper. Study note: this file exists purely to turn one harness into multiple I/O-mode regressions.
