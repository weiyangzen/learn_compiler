# Research: sources/bpf-next/include/linux/net.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/net.h`
- Purpose: central kernel networking/socket API header, defining socket objects, protocol ops, family registration, and kernel socket helpers.
- Important symbols: `sockopt_t`, `enum socket_flags`, `enum sock_type`, `struct socket_wq`, `struct socket`, `read_descriptor_t`, `struct proto_ops`, `struct net_proto_family`, socket lifecycle functions (`sock_create*`, `sock_release`, `sock_sendmsg`, `kernel_*` helpers), ratelimited logging macros.
- Dependencies/integration: spans file/socket integration, poll/wait queues, RCU, uio/iov iterators, kernel messaging, and module aliasing for protocol families.
- Risks/study notes: `proto_ops` is a large ABI-like contract for protocol stacks; several callbacks have non-obvious invariants documented inline, especially `recvmsg` and the “sock lock already held” section. `sendpage_ok()` shows explicit VM assumptions that affect zero-copy/sendpage safety.
