# Research: sources/bpf-next/net/ipv6/ioam6_iptunnel.c

Source group: `group-004078-eb50c7a0684b`
Grouped report: `Docs/researches/groups/group-004078-eb50c7a0684b_research.md`

## `sources/bpf-next/net/ipv6/ioam6_iptunnel.c`
- Purpose: lightweight tunnel (`lwtunnel`) implementation for inserting IPv6 IOAM hop-by-hop options inline or via IPv6 encapsulation.
- Important symbols: `struct ioam6_lwt`, `struct ioam6_lwt_encap`, `ioam6_build_state()`, `ioam6_output()`, `ioam6_do_inline()`, `ioam6_do_encap()`, `ioam6_encap_cmp()`, `ioam6_iptun_ops`.
- Dependencies/config: depends on lwtunnel infrastructure, dst cache, IPv6 route lookup, `ioam6_namespace()`/`ioam6_fill_trace_data()`, and netlink attribute policy `ioam6_iptunnel_policy`.
- Integration role: parses route encap attributes into persistent tunnel state, injects IOAM hop-by-hop data at output time, optionally rate-limited by `k over n` frequency counters, and caches transformed-route destinations.
- Risks: trace validation rejects several bits but mostly trusts caller-provided header layout; `atomic_fetch_inc(&pkt_cnt)` drives frequency selection without wrap mitigation beyond modulo behavior; the fake `null_dst` trick is subtle and required to avoid dst-cache reference loops when transformation keeps the same destination.
- Study notes: mode `AUTO` chooses inline for local packets (`!skb->dev`) and encapsulation for transit packets; `cmp_encap()` only compares namespace ID from the trace header, not the full trace header contents.
