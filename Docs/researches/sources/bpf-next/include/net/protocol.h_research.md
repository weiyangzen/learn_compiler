# Research: sources/bpf-next/include/net/protocol.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/protocol.h`
- Purpose: registration API and core type definitions for IP/IPv6 protocol dispatch and socket protocol switch tables.
- Important symbols: `struct net_protocol`, `struct inet6_protocol`, `struct net_offload`, `struct inet_protosw`, protocol arrays (`inet_protos`, `inet_offloads`, `inet6_protos`), and add/del/register APIs.
- Dependencies: IPv4/IPv6 headers, skbuff, netdevice; IPv6 pieces are config-gated.
- Integration role: used by L4/extension-header code to register packet handlers, error handlers, and socket type/protocol mappings with the networking core.
- Risks/study notes: `MAX_INET_PROTOS` is hard-fixed to 256; handler/error hooks are performance-critical and invoked from core receive paths; IPv6 offload flags reuse `net_offload.flags`.
