# Research: sources/bpf-next/tools/include/uapi/linux/if_link.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/if_link.h`
Purpose: the main rtnetlink link-layer UAPI, spanning device stats, link attributes, AF-specific nested attributes, and a very large set of per-link-type configuration enums. Important symbols include `rtnl_link_stats[64]`, `rtnl_hw_stats64`, the huge `IFLA_*` namespace, bridge/bridge-port/VLAN/VXLAN/GENEVE/BOND/VF/XDP/TUN/RMNET/DSA-related enums and structs, plus `tunnel_msg` and stats filter schemas; dependencies are `linux/types.h` and `linux/netlink.h`. Integration role: this is effectively the central schema for `RTM_{GET,NEW,SET}LINK` and related netdevice netlink interactions, covering both generic and link-kind-specific payloads. Risks/study notes: this file is highly nested and comment-driven; attribute meaning depends heavily on context (`IFLA_LINKINFO`, AF spec, link kind), and many enums represent nested attribute IDs rather than user-visible integer settings.
