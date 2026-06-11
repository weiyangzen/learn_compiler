# Research: sources/bpf-next/security/selinux/include/netif.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/netif.h`
- Purpose: interface for the network-interface SID cache.
- Important symbols: `sel_netif_flush()`, `sel_netif_sid()`.
- Dependencies: network namespace type.
- Integration role: used by packet ingress/egress checks in `hooks.c` to translate interface indices into SELinux netif SIDs.
- Risks: cache semantics are opaque here; policy reset must flush it, which `hooks.c` does via AVC callback.
- Study notes: pair with packet paths like `selinux_inet_sys_rcv_skb()` and `selinux_ip_postroute()`.
