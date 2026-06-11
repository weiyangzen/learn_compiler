# Research: sources/bpf-next/net/ipv6/seg6_local.c

Source group: `group-004083-b3e0085522be`
Grouped report: `Docs/researches/groups/group-004083-b3e0085522be_research.md`

## `sources/bpf-next/net/ipv6/seg6_local.c`
- Purpose: SRv6 local processing engine for `LWTUNNEL_ENCAP_SEG6_LOCAL`; it implements End/End.X/End.T/End.DX*/End.DT*/End.B6/End.BPF behaviors, plus netlink parsing/serialization for behavior configuration.
- Important symbols: `struct seg6_local_lwt` is the per-tunnel state; `struct seg6_action_desc` and `seg6_action_table[]` define required/optional attrs and packet handlers; `seg6_action_params[]` maps each netlink attr to parse/put/cmp/destroy callbacks.
- Flavor support: RFC8986 flavor logic is split between NEXT-C-SID helpers (`seg6_next_csid_*`) and PSP table-driven actions (`flv8986_act_tbl`, `seg6_local_flv8986_act_lookup()`); compile-time checks enforce byte-aligned locator/node-function defaults.
- Data plane dependencies: heavy use of IPv6/SRH helpers (`seg6_get_srh`, `seg6_validate_srh`, `seg6_do_srh_*`), routing lookups (`ip6_route_*`, `fib6_get_table`), netfilter hooks, HMAC validation behind `CONFIG_IPV6_SEG6_HMAC`, and optional VRF behavior behind `CONFIG_NET_L3_MASTER_DEV`.
- Integration role: registers `seg6_local_ops` with lwtunnel core, so route/lwt netlink state creation feeds directly into the packet input path `seg6_local_input()`; `fill_encap/get_encap_size/cmp_encap` make the state serializable and comparable from rtnetlink.
- Risks: many handlers mutate `skb` headers in-place and rely on correct pull/writeability state; optional and required attr sets must remain disjoint; per-CPU counter accounting and BPF SRH state use lock/RCU-sensitive paths; unsupported combinations may compile out silently via `#ifdef` and leave actions unavailable.
- Study notes: the file is organized as packet handlers first, then action tables, then netlink attr parsers/builders, then lwtunnel registration. Reading `seg6_action_table[]`, `parse_nla_action()`, and `seg6_local_input_core()` gives the control flow quickly.
