# Research: sources/bpf-next/include/uapi/linux/if_tunnel.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/if_tunnel.h`
- Purpose: ioctl and netlink UAPI for IP/GRE/VTI/SIT tunnel configuration plus generic tunnel flag definitions.
- Important symbols: `SIOC*TUNNEL`, GRE flag macros and testers, `struct ip_tunnel_parm`, `struct ip_tunnel_prl`, `struct ip_tunnel_6rd`; attr enums `IFLA_IPTUN_*`, `IFLA_GRE_*`, `IFLA_VTI_*`; encapsulation types `TUNNEL_ENCAP_*`; old `TUNNEL_*` flags and new `IP_TUNNEL_*_BIT` enum.
- Dependencies/integration: includes IP/IPv6/interface headers and byteorder helpers; shared by ioctl-era tunnel tooling and rtnetlink-based configuration.
- Risks: dual old/new flag encodings are easy to misuse; comments explicitly warn that old `__be16` tunnel flags are exhausted and unsuitable for widening on little-endian systems. Structs embed `struct iphdr`, so layout follows kernel IP header UAPI.
- Study notes: track three layers separately: legacy ioctl structs, rtnetlink attrs, and generic flag-bit taxonomy.
