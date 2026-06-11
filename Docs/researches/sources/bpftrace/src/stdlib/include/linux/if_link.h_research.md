# Research: sources/bpftrace/src/stdlib/include/linux/if_link.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/if_link.h`
- Purpose: large rtnetlink UAPI for network-link attributes, link statistics, tunnel/device-specific nested attributes, and XDP attachment metadata.
- Important symbols: stats structs (`rtnl_link_stats`, `rtnl_link_stats64`, `rtnl_hw_stats64`), `rtnl_link_ifmap`; top-level `IFLA_*` enum; many nested attribute enums for bridge, bridge ports, VLAN, MACVLAN, VRF, MACSEC, IPVLAN, VXLAN, GENEVE, BOND, VF management, stats, XDP, TUN, RMNET, MCTP, DSA, OVPN; supporting structs like `ifla_vlan_flags`, `ifla_vf_mac`, `ifla_vxlan_port_range`, `tunnel_msg`.
- Dependencies: `linux/types.h`, `linux/netlink.h`; some compatibility macros depend on `struct ifinfomsg` from unseen headers.
- Integration role: primary ABI contract for configuring and querying netdevices over rtnetlink, including modern features like XDP, AF-specific attrs, offload stats, and virtual-link types.
- Risks/study notes: enum ordering and struct layout are ABI-critical; many fields are network byte order (`__be16`, `__be32`) or nested netlink attrs rather than plain structs; the header is extensive, so study by subsystem rather than linearly.
