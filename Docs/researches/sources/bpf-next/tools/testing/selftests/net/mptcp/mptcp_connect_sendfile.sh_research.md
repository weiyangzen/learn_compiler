# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_connect_sendfile.sh

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_connect_sendfile.sh`
Wrapper around `mptcp_connect.sh` forcing `-m sendfile`, selecting the sendfile-based transfer path in `mptcp_connect.c`. It integrates as another mode-specific ksft entry with shared orchestration and oracles. Risks are inherited from the main harness plus sendfile’s regular-file requirements. Study note: useful for covering zero-copy-ish kernel send paths without duplicating the network scenario logic.
