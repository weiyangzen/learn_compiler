# Research: sources/bpf-next/net/ipv4/xfrm4_tunnel.c

Source group: `group-004075-cf2315678ed1`
Grouped report: `Docs/researches/groups/group-004075-cf2315678ed1_research.md`

## `sources/bpf-next/net/ipv4/xfrm4_tunnel.c`
- Purpose and role: IPv4 IP-in-IP XFRM tunnel type/module, registering the `IPPROTO_IPIP` transform and XFRM tunnel handlers for AF_INET and optionally AF_INET6.
- Important symbols and dependencies: `ipip_type`, `ipip_init_state()`, `ipip_output()`, `ipip_xfrm_rcv()`, `xfrm_tunnel_handler`, optional `xfrm64_tunnel_handler`, and module init/exit registration with XFRM type/tunnel registries.
- Risks and study notes: state init strictly forbids non-tunnel mode and forbids encapsulation; registration ordering and cleanup paths matter because both transform type and tunnel handlers must stay paired; study with `xfrm4_protocol.c` for inbound dispatch context.
