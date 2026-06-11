# Research: sources/bpf-next/samples/bpf/tc_l2_redirect_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tc_l2_redirect_kern.c`
- Purpose: TC clsact programs that detect selected VIP traffic and redirect it into IPIP or IPv6 tunnel devices, plus a guard program that drops non-tunnel VIP traffic on the remote side.
- Key pieces: legacy pinned-array map `tun_iface` stores one output ifindex; `is_vip_addr()` matches `10.10.1.0/24` for IPv4 and only the first 32 bits of `2401:face::/32` for IPv6; sections `l2_to_iptun_ingress_forward`, `l2_to_iptun_ingress_redirect`, `l2_to_ip6tun_ingress_redirect`, and `drop_non_tun_vip` implement forwarding, encapsulation metadata setup via `bpf_skb_set_tunnel_key()`, and enforcement.
- Integration/risk/study notes: loaded by `tc` and coordinated by the shell script plus `tc_l2_redirect_user.c`; uses old `bpf_elf_map`/global pinning style instead of modern CO-RE/libbpf map declarations; tunnel endpoints and TTL are hard-coded, helper return values are ignored, and IPv6 VIP matching is prefix-only rather than full-address aware.
