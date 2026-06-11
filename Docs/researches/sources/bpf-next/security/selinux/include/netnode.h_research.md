# Research: sources/bpf-next/security/selinux/include/netnode.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/netnode.h`
- Purpose: interface for node-address-to-SID lookup/cache.
- Important symbols: `sel_netnode_flush()`, `sel_netnode_sid()`.
- Dependencies: only basic types.
- Integration role: used in bind/connect/packet routing checks to translate IPv4/IPv6 addresses into SELinux node labels.
- Risks: none visible here beyond dependence on policy-reset flushing.
- Study notes: follow calls from `selinux_socket_bind()`, `selinux_inet_sys_rcv_skb()`, and `selinux_ip_postroute()`.
