# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_fs.c

Source group: `group-002560-5266118bf1ac`
Grouped report: `Docs/researches/groups/group-002560-5266118bf1ac_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_fs.c`
- Purpose: builds and manages mlx5 receive-side flow steering for the Ethernet driver: TTC tables, L2 MAC filtering, VLAN filtering/traps, promiscuous/allmulti state, vport address/VLAN context sync, and hooks for ethtool/arfs/PTP/TC/TLS/UDP submodules.
- Important symbols/configuration:
  - `struct mlx5e_flow_steering` is the central steering object, holding namespaces, tables, feature submodules, debugfs root, and state flags like `state_destroy` and `vlan_strip_disable`.
  - VLAN path: `struct mlx5e_vlan_table`, `mlx5e_add_vlan_rule()`, `mlx5e_fs_vlan_rx_add_vid()`, `mlx5e_fs_vlan_rx_kill_vid()`, and trap helpers.
  - L2 path: hash-based address tracking via `struct mlx5e_l2_hash_node`, `mlx5e_handle_netdev_addr()`, `mlx5e_add_l2_flow_rule()`, and MPFS updates.
  - TTC path: `mlx5e_set_ttc_params()`, `mlx5e_create_ttc_table()`, `mlx5e_create_inner_ttc_table()`.
  - Compile-time feature gates: `CONFIG_MLX5_EN_RXNFC`, `CONFIG_MLX5_EN_ARFS`, `CONFIG_MLX5_EN_TLS`.
- Dependencies visible here:
  - mlx5 flow-table APIs (`mlx5_create_flow_table`, flow groups, destinations, TTC helpers, namespace access).
  - Vport context mutation APIs for VLAN lists, MAC lists, and promiscuous flags.
  - MPFS MAC programming and PTP/arfs/TC/ethtool steering subcomponents.
  - Netdevice address lists and feature updates.
- Integration role:
  - Provides the hardware classifier topology that higher-level features target.
  - `mlx5e_create_flow_steering()` wires together namespaces, optional ARFS, TTC, L2, VLAN, PTP, and ethtool steering; `mlx5e_destroy_flow_steering()` unwinds them in reverse.
  - Serves as the common substrate for both normal netdev RX mode behavior and ethtool RXNFC rule installation.
- Risks:
  - Ordering is critical: table/group creation and destruction depend on exact sequencing, especially trap rules and `state_destroy` transitions.
  - Vport context limits (`log_max_vlan_list`, UC/MC list sizes) can truncate programmed state; code warns but still drops excess entries.
  - Promisc/allmulti/broadcast state interacts with VLAN stripping and uplink-rep mode; behavior differences are explicit and easy to miss.
  - Hash bookkeeping for L2 addresses uses action flags and deferred apply semantics; stale action/state mismatches would affect both flow rules and MPFS programming.
- Study notes:
  - Follow packet path hierarchy as `promisc/vlan/l2 -> ttc -> TIR`.
  - The file mixes “flow table objects” and “vport context programming”; both are required for correct receive behavior.
  - `state_destroy` is counterintuitively used to gate whether RX-mode programming is active; track its meaning before modifying lifecycle code.
