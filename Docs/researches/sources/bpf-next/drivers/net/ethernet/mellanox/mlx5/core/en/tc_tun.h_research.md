# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun.h

Source group: `group-002557-d7776eca0a1a`
Grouped report: `Docs/researches/groups/group-002557-d7776eca0a1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun.h`
Purpose: interface definition for tunnel offload plugins. Key symbols/config: tunnel type enum, `struct mlx5e_encap_key`, and `struct mlx5e_tc_tunnel` function table (`can_offload`, `calc_hlen`, `init_encap_attr`, `generate_ip_tun_hdr`, parse callbacks, equality callback, optional `get_remote_ifindex`); exported globals `vxlan_tunnel`, `geneve_tunnel`, `gre_tunnel`, `mplsoudp_tunnel`; `CONFIG_MLX5_ESWITCH` gates availability. Dependencies/integration: generic tunnel/encap code dispatches entirely through this vtable. Risks/study notes: this is a contract header more than logic; the main thing to track is which callbacks each protocol actually implements and what assumptions generic code makes about them.
