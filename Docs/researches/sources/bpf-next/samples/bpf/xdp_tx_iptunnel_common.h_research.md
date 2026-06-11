# Research: sources/bpf-next/samples/bpf/xdp_tx_iptunnel_common.h

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp_tx_iptunnel_common.h`
- Purpose: shared key/value definitions for the XDP IP-tunneling sample.
- Key pieces: `struct vip` identifies a service by destination address, destination port, address family, and L4 protocol; `struct iptnl_info` describes source/destination tunnel endpoints, family, and destination MAC; `MAX_IPTNL_ENTRIES` caps configured mappings.
- Integration/risk/study notes: used identically by kernel and userspace halves of the tunnel sample, so this header is an ABI contract; address fields are unions over v4/v6 arrays, making endianness and exact fill rules important when populating maps.
