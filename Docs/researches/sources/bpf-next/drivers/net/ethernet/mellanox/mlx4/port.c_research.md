# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/port.c

Source group: `group-002552-11e7bfb0c786`
Grouped report: `Docs/researches/groups/group-002552-11e7bfb0c786_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/port.c`
- Purpose: manages port-level MAC/VLAN/GID tables, port capability programming, multicast/vlan filter command wrappers, RoCE GID ownership, cable EEPROM reads, and assorted Ethernet/IB port settings.
- Important symbols: MAC/VLAN cache ops (`mlx4_register_*`, `mlx4_unregister_*`, `mlx4_bond_*`, `mlx4_unbond_*`), `mlx4_common_set_port()` for SET_PORT mediation, `mlx4_get_slave_num_gids()` / `mlx4_get_base_gid_ix()` for per-slave RoCE partitioning, `mlx4_get_module_info()` for module EEPROM access, and helpers like `mlx4_SET_PORT_general/qpn_calc/user_mtu/user_mac/fcs_check/VXLAN/BEACON`.
- Configuration/state: tables keep `entries`, `refs`, `is_dup`, `max`, and `total`, protected by per-table mutexes. Multi-function bonding logic mirrors MAC/VLAN entries across two Ethernet ports when HA-style behavior is possible. SET_PORT handling enforces different permissions for master vs slave functions.
- Dependencies: firmware mailbox commands (`MLX4_CMD_SET_PORT`, `MLX4_CMD_MAD_IFC`, `MLX4_CMD_SET_MCAST_FLTR`), port capability fields in `dev->caps`, multifunc/slave state in `mlx4_priv->mfunc.master`, and bitmap/topology helpers such as `mlx4_phys_to_slaves_pport()` and `mlx4_get_active_ports()`.
- Integration role: this is the policy and cache layer between Linux-facing port configuration and firmware port tables. It coordinates virtualization constraints, mirrored state for bonded ports, and user-visible settings like MTU, pause, VXLAN steering, and cable diagnostics.
- Risks: concurrency is nontrivial because dual-port duplication takes two mutexes with ordering rules; duplicate-entry failure paths can leave primary table programmed while duplicate programming is skipped; `__mlx4_unregister_mac()` appears to decrement `table->total` twice in the duplicated-port cleanup path instead of decrementing `dup_table->total`, which is worth verifying; GID partition logic assumes a valid nonzero VF count for divisions.
- Study notes: the file mixes pure cache updates with command mediation. Read it in three passes: MAC/VLAN table maintenance, SET_PORT virtualization policy, then RoCE/cable helpers. The cable path uses MAD `attr_id 0xFF60` and switches EEPROM addressing rules by detected module ID.
