# Research: sources/bpf-next/samples/bpf/xdp_router_ipv4_user.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp_router_ipv4_user.c`
- Purpose: user control-plane and stats runner for the IPv4 XDP router sample, keeping BPF route/ARP maps synchronized with kernel netlink state.
- Key pieces: uses generated skeleton `xdp_router_ipv4.skel.h` plus `DEFINE_SAMPLE_INIT(xdp_router_ipv4)`; `monitor_routes_thread()` subscribes to route and neighbor multicast groups, `read_route()` / `read_arp()` translate netlink events into updates for `lpm_map`, `exact_match`, `arp_table`, and `tx_port`; `sample_run()` prints stats while the background thread refreshes control-plane state.
- Integration/risk/study notes: depends on `xdp_sample_user.*`, pthreads, netlink, and the skeleton build flow; route parsing is fairly ad hoc, with binary attributes converted through `sprintf()`/`atoi()` and strong endianness/format assumptions; it subscribes to IPv6 route groups even though the dataplane program is IPv4-only.
