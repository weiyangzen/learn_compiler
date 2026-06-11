# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_diag.c

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_diag.c`
Netlink SOCK_DIAG query helper for MPTCP: can query a full MPTCP socket by token (`-t`) or inspect a TCP subflow by address/port tuple (`-s`), parse inet diag attributes, print a local `mptcp_info` view, and decode nested subflow flags/tokens/sequence mapping info. Dependencies are netlink sock_diag APIs, inet diag attribute layouts, and MPTCP-specific nested attribute conventions; integration is as an oracle binary used by `diag.sh`. Risks: the local `struct mptcp_info` and attribute enums must track kernel layouts, and the `-s` parser only handles simple IPv4 `addr:port addr:port` text. Study note: the code contains compatibility padding logic for older kernels returning shorter `INET_DIAG_INFO` payloads.
