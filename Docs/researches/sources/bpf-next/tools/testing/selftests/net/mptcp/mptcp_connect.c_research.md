# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_connect.c

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_connect.c`
Main native I/O exerciser for MPTCP/TCP selftests: supports client/server roles, MPTCP or TCP sockets, poll/mmap/sendfile/splice transfer modes, repeated reconnect/disconnect, Fast Open, transparent sockets, socket marks, cmsg validation (`SO_TIMESTAMPNS_NEW`, `TCP_INQ`), truncation/fastclose scenarios, and randomized paced writes. Key structures are `cfg_*` globals, `wstate`, and `tcp_inq_state`; major logic lives in socket setup (`sock_listen_mptcp`, `sock_connect_mptcp`), transfer engines (`copyfd_io_*`), and option parsers. Dependencies are libc/netdb, Linux socket APIs, MPTCP protocol support, optional TCP ULP behavior, and kernel features under test; integration is as the reusable binary launched by many MPTCP shell scripts. Risks: large global configuration surface, subtle reconnect/disconnect semantics, mode-specific assumptions about regular-file input, and many timing/error branches that can be environment-sensitive. Study note: the code intentionally tests ULP invariants (`TCP_ULP`) on created sockets, not just data transfer.
