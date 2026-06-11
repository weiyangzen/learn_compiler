# Research: sources/bpf-next/tools/include/uapi/linux/tcp.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/tcp.h`
- Purpose: Linux TCP UAPI covering wire header layout, socket options, repair APIs, `TCP_INFO`, MD5 signatures, zerocopy receive, and netlink-exported stats attrs.
- Important symbols: `struct tcphdr`, `tcp_flag_word`, `TCP_FLAG_*`, many `TCP_*` sockopts, repair structs, `enum tcp_ca_state`, large `struct tcp_info`, `struct tcp_md5sig`, `tcp_zerocopy_receive`.
- Dependencies: `<asm/byteorder.h>`, `<linux/socket.h>`, `<linux/types.h>`.
- Integration role: used by applications, tracing tools, and networking stacks in userspace for configuration, introspection, and packet/header parsing.
- Risks: `struct tcphdr` bitfields are endian-dependent; `tcp_info` grows over time so consumers should size-check via sockopt length; some sockopts are expert-only and can disrupt protocol invariants (`TCP_REPAIR*`).
- Study notes: this header mixes wire-format definitions and socket-control ABI; `TCP_NLA_*` is for ancillary/netlink stats, not sockopt IDs.
