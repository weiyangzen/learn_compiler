# Research: sources/bpf-next/include/uapi/linux/if_link.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/if_link.h`
- Purpose: primary UAPI contract for netdevice link configuration/statistics over rtnetlink and related netlink families. It mixes generic link attrs with per-link-type attribute namespaces.
- Important symbols: `rtnl_link_stats{,64}`, `rtnl_hw_stats64`, `rtnl_link_ifmap`; top-level `IFLA_*` enum; many nested attr enums for bridge, bridge port, VLAN, MACVLAN, VRF, MACSEC, XFRM, IPVLAN, NETKIT, VXLAN, GENEVE, BOND, VF/SR-IOV, XDP, stats, tun/rmnet/mctp/dsa/ovpn. `*_MAX` macros and sentinel `__*MAX` values define ABI bounds.
- Dependencies/integration: depends on `linux/types.h` and `linux/netlink.h`; consumed by rtnetlink messages, `iproute2`, drivers, BPF/XDP tooling, and userspace link-management code. `IFLA_RTA`/`IFLA_PAYLOAD` compatibility helpers are userspace-only.
- Risks: extremely ABI-sensitive; enum ordering, struct layout, endianness (`__be16` in tunnel/VXLAN ranges), and comments defining semantics matter. Several aliases/deprecated fields exist (`IFLA_TARGET_NETNSID`, `IFLA_DSA_MASTER`, legacy bridge attrs), so parsers must tolerate overlap and version skew.
- Study notes: read hierarchically: generic `IFLA_*` first, then per-kind nested attrs under `IFLA_LINKINFO`/`IFLA_INFO_*`, then stats/XDP sections. The long comments are normative behavior, not just documentation.
