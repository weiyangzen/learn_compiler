# Research: sources/bpf-next/net/mctp/route.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mctp/route.c`
- Purpose: MCTP routing, tag/key management, fragmentation/reassembly, packet receive hook, route netlink API, and optional flow tracking.
- Important symbols: `mctp_route_lookup`, `mctp_local_output`, `mctp_dst_input/output`, `mctp_alloc_local_tag`, `mctp_lookup_key`, `mctp_do_fragment_route`, `mctp_route_add/remove`.
- Dependencies: packet type hook on `ETH_P_MCTP`, per-net route/bind/key tables, neighbour lookup, device refs, skb extensions when `CONFIG_MCTP_FLOWS`.
- Integration role: the protocol core: outbound sendmsg uses dst lookup + fragmentation; inbound packets are routed to local delivery or onward output, with reassembly and socket matching by bind or key.
- Risks: heavy concurrency around `keys_lock` plus per-key lock; reassembly state and manual/preallocated tag semantics are complex; route lookup allows gateway chains up to depth 32 and silently fails beyond that.
- Study notes: bind matching widens from exact `(dest,src)` to network-only/ANY; tag ownership uses inverse on-wire semantics (`MCTP_HDR_FLAG_TO` vs userspace `MCTP_TAG_OWNER`); source EID is taken from the first local address on the chosen device.
