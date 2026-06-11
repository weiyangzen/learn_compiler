# Research: sources/bpf-next/include/net/ip_tunnels.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/ip_tunnels.h`
Provides the generic IP tunnel substrate used by IPv4 and partly by IPv6 tunnel drivers: tunnel key/info structs, encapsulation metadata, per-net tunnel registries, common tunnel objects, helper macros for tunnel flags, RX/TX helpers, metadata mode, and encap-op registration. Dependencies span skb/netdevice infrastructure, flow, DSCP/ECN, lwtunnel, dst cache, GRO, and conditionally IPv6 route/FIB headers; integration role is shared plumbing for SIT/GRE/VXLAN-like tunnel devices and metadata-based tunnels. Risks are dense flag/bitset manipulation, multiple memory layouts (`ip_tunnel_info` flexible options, per-CPU stats, XDP-ish metadata paths), and mixed CONFIG_INET/CONFIG_IPV6 compilation paths; study tunnel-key initialization, metadata caching rules, headroom adjustment, and completion/stat helpers.
