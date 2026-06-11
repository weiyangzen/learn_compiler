# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/mcg.c

Source group: `group-002551-339d17455b76`
Grouped report: `Docs/researches/groups/group-002551-339d17455b76_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/mcg.c`
- Purpose: multicast/unicast group steering and DMFS rule programming. It manages MGM/AMGM entries for legacy steering modes, promiscuous QP bookkeeping, and translation of software flow specs into firmware flow-steering commands.
- Important symbols/configuration: `mlx4_get_mgm_entry_size()`, `mlx4_get_qp_per_mgm()`, `find_entry()`, `mlx4_qp_attach_common()`, `mlx4_qp_detach_common()`, `add_promisc_qp()`, `remove_promisc_qp()`, `mlx4_flow_attach()/detach()`, `mlx4_multicast_attach()/detach()`, `mlx4_unicast_attach()/detach()`, `mlx4_flow_steer_promisc_add()/remove()`, `mlx4_trans_to_dmfs_attach()`. Hardware encoding tables: `__promisc_mode`, `__sw_id_hw`, `__rule_hw_sz`.
- Dependencies: firmware command helpers (`mlx4_cmd`, `mlx4_cmd_box`, `mlx4_cmd_imm`), mailbox allocation, `mlx4_bitmap` allocator for AMGM slots, `mlx4_priv(dev)->mcg_table` mutex/bitmap, steering lists in `mlx4_priv(dev)->steer`, and capability fields such as `dev->caps.steering_mode`, `num_qp_per_mgm`, `flags`.
- Integration role: bridges upper-layer consumers (Ethernet, IB, VF wrappers) to either legacy hardware multicast tables or device-managed flow steering. It also keeps software shadow state for promiscuous QPs so later attach/detach operations can preserve duplicated membership semantics.
- Risks: correctness depends on tight synchronization around `mcg_table.mutex`; duplicate-promisc bookkeeping is subtle and easy to desynchronize from firmware state; MGM membership limits return `-ENOMEM` rather than a more semantic policy error; attach/detach behavior differs significantly across A0/B0/DMFS and mfunc vs non-mfunc modes.
- Study notes: read in three layers: command wrappers, legacy MGM chain management (`find_entry`, attach/detach common), then DMFS rule encoding (`parse_trans_rule`, `mlx4_flow_attach`). The `gid[7]` bit twiddling for ETH UC/MC steering is an important wire-format detail.
