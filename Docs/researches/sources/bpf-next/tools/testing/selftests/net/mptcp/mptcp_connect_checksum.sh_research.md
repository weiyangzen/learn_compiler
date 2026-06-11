# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_connect_checksum.sh

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_connect_checksum.sh`
Thin wrapper that runs `mptcp_connect.sh` with `-C` and renames the ksft test via `MPTCP_LIB_KSFT_TEST`. Dependency and integration are straightforward: it exists to reuse the main harness while forcing MPTCP data checksum coverage. Risk surface is inherited entirely from `mptcp_connect.sh`. Study note: this pattern keeps TAP naming distinct without duplicating logic.
