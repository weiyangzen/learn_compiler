# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun.c

Source group: `group-002557-d7776eca0a1a`
Grouped report: `Docs/researches/groups/group-002557-d7776eca0a1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun.c`
Purpose: generic tunnel-offload helper layer for selecting tunnel implementations, resolving routes/neighbors, building encapsulation headers, and parsing tunnel decap matches into mlx5 flow specs. Key symbols: `mlx5e_get_tc_tun()`, IPv4/IPv6 route lookup helpers, `mlx5e_tc_tun_create_header_{ipv4,ipv6}()`, `mlx5e_tc_tun_route_lookup()`, `mlx5e_tc_tun_parse()`, and generic UDP-port parsing. Dependencies/integration: depends on tunnel-specific vtables from `tc_tun_*.c`, kernel routing/neighbour APIs, eswitch/uplink/lag helpers, and packet-reformat allocation; it bridges generic TC parsing to protocol-specific tunnel handlers and route-dependent encap state. Risks/study notes: routing choice is topology-sensitive (uplink vs rep vs VLAN vs LAG/OVS), neighbor validity is asynchronous, outer fragments are forced to software handling, and feature gating is scattered across protocol parsers and capability checks.
