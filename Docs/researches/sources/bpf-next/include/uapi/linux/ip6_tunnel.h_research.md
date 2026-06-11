# Research: sources/bpf-next/include/uapi/linux/ip6_tunnel.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/ip6_tunnel.h`
Purpose: UAPI for configuring IPv6 tunnel devices. Important symbols: tunnel flags `IP6_TNL_F_*`, TLV/default encapsulation limits, and `struct ip6_tnl_parm` / `ip6_tnl_parm2` with addresses, flowinfo, and optional keying fields. Dependencies/integration: depends on `<linux/if.h>` for `IFNAMSIZ` and `<linux/in6.h>` for `in6_addr`; used by tunnel netdevice control paths and userspace network config tools. Risks/study notes: `parm2` is an ABI extension rather than replacement, so code must distinguish which struct/version a control path expects.
