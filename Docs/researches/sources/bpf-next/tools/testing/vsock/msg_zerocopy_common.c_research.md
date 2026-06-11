# Research: sources/bpf-next/tools/testing/vsock/msg_zerocopy_common.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/testing/vsock/msg_zerocopy_common.c`
- Purpose: validates zerocopy completion notifications from the socket error queue.
- Important symbols: `vsock_recv_completion()` inspects `struct cmsghdr` and `struct sock_extended_err`, checks `SOL_VSOCK`, `VSOCK_RECVERR`, `SO_EE_ORIGIN_ZEROCOPY`, and whether fallback-to-copy occurred.
- Dependencies: `recvmsg(MSG_ERRQUEUE)`, Linux errqueue ABI, constants from `msg_zerocopy_common.h`.
- Integration role: shared assertion helper for zerocopy feature tests and perf tooling.
- Risks: expects exact ABI shape and semantics from kernel errqueue delivery; any transport-specific deviation aborts the program.
- Study notes: the optional `zerocopied` pointer lets callers distinguish “must be zerocopy”, “must be copied fallback”, and “don’t care”.
