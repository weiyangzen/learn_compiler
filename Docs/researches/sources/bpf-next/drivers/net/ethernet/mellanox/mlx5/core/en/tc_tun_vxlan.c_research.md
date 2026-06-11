# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_vxlan.c

Source group: `group-002557-d7776eca0a1a`
Grouped report: `Docs/researches/groups/group-002557-d7776eca0a1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_vxlan.c`
Purpose: VXLAN tunnel plugin with optional GBP support. Key symbols: port-capability checks via `mlx5_vxlan_lookup_port()`, `mlx5e_gen_ip_tunnel_header_vxlan()`, VNI/GBP parsing, remote-ifindex helper, and exported `vxlan_tunnel`. Dependencies/integration: uses mlx5 VXLAN port registry and generic tunnel parser/encap manager; decap matching writes either symbolic VNI fields or raw tunnel-header misc5 fields when GBP options are present. Risks/study notes: offload requires prior HW port registration, GBP matching needs different hardware capabilities than plain VNI, and mixing symbolic vs custom tunnel header fields is explicitly avoided.
