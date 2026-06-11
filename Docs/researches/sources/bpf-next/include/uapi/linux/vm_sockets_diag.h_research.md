# Research: sources/bpf-next/include/uapi/linux/vm_sockets_diag.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/vm_sockets_diag.h`
Purpose: sock_diag request/response ABI for enumerating AF_VSOCK sockets. It defines `struct vsock_diag_req` and `struct vsock_diag_msg` with family/type/state/shutdown/CID/port/cookie fields. Depends only on `linux/types.h`; integration role is netlink diagnostics tooling. Risk/study note: several request fields are documented as reserved/must be zero, so forward compatibility depends on callers honoring that.
