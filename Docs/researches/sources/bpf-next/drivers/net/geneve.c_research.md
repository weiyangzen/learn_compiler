# Research: sources/bpf-next/drivers/net/geneve.c

Source group: `group-002681-e624b682b26f`
Grouped report: `Docs/researches/groups/group-002681-e624b682b26f_research.md`

## `sources/bpf-next/drivers/net/geneve.c`
- Purpose: full Geneve tunnel netdevice implementation for Linux, covering per-netns device/socket management, RX decapsulation, TX encapsulation, GRO/GSO support, and rtnetlink configuration.
- Important symbols: `struct geneve_dev`, `struct geneve_sock`, `struct geneve_config`, `geneve_udp_encap_recv()`, `geneve_rx()`, `geneve_gro_receive()/geneve_gro_complete()`, `geneve_build_skb()`, `geneve_xmit_skb()/geneve6_xmit_skb()`, `geneve_nl2info()`, `geneve_configure()`, `geneve_link_ops`. `log_ecn_error` is a module parameter controlling ECN corruption logging.
- Dependencies/config: relies on UDP tunnel helpers, `ip_tunnel_info`, `dst_cache`, `gro_cells`, rtnl/pernet infrastructure, and optional IPv6 (`CONFIG_IPV6`). Netlink policy exposes VNI, remote IP, TTL/TOS, DF mode, metadata mode, UDP checksum controls, port range, `inner_proto_inherit`, and `gro_hint`.
- Integration role: registers rtnl kind `"geneve"`, publishes rx ports to lower devices via notifier callbacks, and exports `geneve_dev_create_fb()` for metadata-driven users such as OVS-style fallback devices. RX lookup is keyed by VNI plus outer source address unless `collect_md` is enabled.
- Risks/study notes: the socket/device lifecycle is RCU-heavy (`sock4/sock6`, VNI hash chains, quiesce/unquiesce paths). GRO hint parsing is explicitly defensive because hints arrive from untrusted peers, but the path is still subtle because it rewrites nested transport/IP lengths and GSO metadata. `collect_md` is mutually exclusive per destination port, and `inner_proto_inherit` changes the device to a point-to-point, headerless netdev, which affects higher-layer expectations. MTU/headroom accounting intentionally ignores Geneve option growth in some places and relies on later PMTU checks.
