# Research: sources/bpf-next/include/uapi/linux/tipc_sockets_diag.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/tipc_sockets_diag.h`
Minimal AF_TIPC socket-diag request ABI. `struct tipc_sock_diag_req` carries family/protocol validation fields and a `tidiag_states` filter, and depends on `<linux/types.h>` plus `<linux/sock_diag.h>`. Integration role is initiating netlink/sock_diag queries for open TIPC sockets. Risk is low-level ABI strictness: padding must be zero and family/protocol must match kernel expectations.
