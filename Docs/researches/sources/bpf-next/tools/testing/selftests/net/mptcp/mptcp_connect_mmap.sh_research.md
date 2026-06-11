# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_connect_mmap.sh

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_connect_mmap.sh`
Wrapper around `mptcp_connect.sh` forcing `-m mmap`, used to exercise the mmap+write transfer path in `mptcp_connect.c`. It depends wholly on the underlying script/binary stack and contributes a separate test identity. Risk and behavior are inherited. Study note: only transfer mode changes; topology and assertions remain the same.
