# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/mptcp_sockmap.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/mptcp_sockmap.c`
Purpose: integrates MPTCP-related sockops with a sockmap redirect path. `mptcp_sockmap_inject()` inserts accepted sockets into `sock_map` when `local_port` matches `trace_port`, storing `helper_ret`; `mptcp_sockmap_redirect()` redirects stream-verdict skbs to `redirect_idx`. Study note: this is mostly plumbing for socket-map update/redirect behavior, with external control via globals.
