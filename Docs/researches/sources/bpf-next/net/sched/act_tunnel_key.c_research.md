# Research: sources/bpf-next/net/sched/act_tunnel_key.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/act_tunnel_key.c`
- Purpose: attaches or releases tunnel metadata (`metadata_dst`) on an skb, enabling TC to drive encapsulation metadata for tunnels such as Geneve, VXLAN, and ERSPAN.
- Important symbols/deps: `tunnel_key_init()` parses tunnel key attrs, validates action mode, builds IPv4/IPv6 metadata via `__ip_tun_set_dst()` / `__ipv6_tun_set_dst()`, optionally initializes dst cache, and loads nested option blobs through `tunnel_key_copy_*_opt()` and `tunnel_key_opts_set()`. Runtime `tunnel_key_act()` either drops existing dst metadata or replaces it with a cloned metadata dst.
- Risks/study notes: options parsing is strict: only one option family may be present and total encoded length must stay within `IP_TUNNEL_OPTS_MAX`. Cleanup paths are resource-sensitive because `dst_release()` is required for SET actions. Study the two-pass option handling: first compute `opts_len`, then populate the metadata blob.
