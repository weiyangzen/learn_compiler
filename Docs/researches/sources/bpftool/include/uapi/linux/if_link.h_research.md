# Research: sources/bpftool/include/uapi/linux/if_link.h

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/include/uapi/linux/if_link.h`
- Purpose: very large rtnetlink UAPI for network link/device configuration, statistics, and nested attribute schemas.
- Important symbols/config: `rtnl_link_stats64`, `rtnl_hw_stats64`, `IFLA_*` top-level link attributes, bridge/bridge-port attribute enums, VLAN/MACVLAN/VRF/MACSEC/IPVLAN/VXLAN/GENEVE/BOND/VF/XDP/TUN/etc. attribute namespaces, `XDP_FLAGS_*`, `IFLA_XDP_*`.
- Dependencies: includes `<linux/types.h>` and `<linux/netlink.h>`; relies on netlink attribute encoding rules from the latter.
- Integration role: defines wire-format constants for any bpftool or libbpf paths interacting with link-related netlink APIs, especially XDP attachment state and interface metadata.
- Risks: extremely ABI-sensitive. The many nested enums must stay in sync with kernel expectations; userspace parsing errors typically show up as silent wrong attribute interpretation rather than compile failures.
- Study notes: for bpftool-relevant reading, the XDP section is the highest-signal subset, but this mirror carries the broader header because netlink integration shares the same namespace.
