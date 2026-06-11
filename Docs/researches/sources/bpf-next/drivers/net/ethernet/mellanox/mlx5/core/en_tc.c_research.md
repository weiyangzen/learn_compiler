# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_tc.c

Source group: `group-002563-54ee1025d11a`
Grouped report: `Docs/researches/groups/group-002563-54ee1025d11a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_tc.c`
- Purpose: main TC flower offload implementation for mlx5 NIC and eswitch paths. It translates cls_flower matches/actions into mlx5 flow specs, flow tables, modify-header programs, counters, tunnel metadata, hairpin forwarding, slow-path rules, and post-action chains.
- Important symbols/configuration:
  - `struct mlx5e_tc_table`: per-netdev TC state for NIC mode: root/miss flow tables, chains, post-actions, hashtable of flows, hairpin table, CT/mapping/debugfs/action-stats handles.
  - `mlx5e_tc_attr_to_reg_mappings[]`: hard-coded register field packing for mapped object IDs, vport metadata, tunnel IDs, CT restore/state/mark/labels, packet color. Many helpers depend on exact offsets/widths.
  - Flow lifecycle: `mlx5e_alloc_flow()`, `mlx5e_tc_add_flow()`, `mlx5e_tc_del_flow()`, `mlx5e_flow_get()/put()`.
  - Rule programming split by namespace: NIC via `mlx5e_add_offloaded_nic_rule()` / `mlx5e_del_offloaded_nic_rule()`, FDB via `mlx5e_tc_offload_fdb_rules()` / `mlx5e_tc_unoffload_fdb_rules()`.
  - Parser/action core: `parse_cls_flower()`, `parse_tc_actions()`, `actions_prepare_mod_hdr_actions()`, `post_process_attr()`.
  - Runtime metadata restore: `mlx5e_tc_update_skb()`, `mlx5e_tc_update_skb_nic()`, tunnel restore helpers.
- Dependencies:
  - Kernel TC/flower APIs: `flow_cls_offload`, `flow_rule`, `flow_action`, dissector keys.
  - mlx5 subsystems: eswitch, chains, CT (`en/tc_ct.h`), tunnel parse/encap, post-act/post-meter, sample, modify-header, counters, mapping, lag/devcom, debugfs, geneve option tracking.
  - Uses firmware-facing layout macros heavily: `MLX5_SET/GET`, `MLX5_ADDR_OF`, flow table/action structs.
- Integration role:
  - Entry points exposed upward include `mlx5e_configure_flower()`, `mlx5e_delete_flower()`, `mlx5e_stats_flower()`, `mlx5e_tc_nic_init()/cleanup()`, `mlx5e_tc_esw_init()/cleanup()`, and block callback `mlx5e_setup_tc_block_cb()`.
  - Bridges software TC semantics to hardware-specific domains: NIC RX tables, FDB/eswitch tables, restore rules, action-miss mappings, internal ports, multipath peer duplication.
  - Also participates in RX completion metadata restoration, so offloaded packets can resume software TC/CT/tunnel handling correctly.
- Risks:
  - Very high statefulness: refcounts, RCU freeing, peer-flow duplication, unready-flow retry lists, hairpin completion waits, and post-act attr chains all need exact teardown ordering.
  - Register packing is brittle; a wrong `moffset/mlen/soffset` breaks CT/tunnel/chain restore silently.
  - Error paths are wide and cross subsystem boundaries; leaks or double-drops are plausible around mod-hdr attach, counters, extra split attrs, hairpin entries, tunnel mappings, and slow-path offload.
  - Capability-gated behavior is scattered (`ignore_flow_level`, loopback regs, flex parser bits, tunnel/ICMP support, split rules), so feature regressions can be device-specific.
- Study notes:
  - Read in layers: flow object model, match parsing, action parsing, offload insertion, teardown, then RX restore path.
  - Track the distinction between `flow->attr` (final attr), extra post-act attrs in `flow->attrs`, and branch attrs (`branch_true/false`).
  - `chain/prio/dest_chain`, `slow path`, `split_count`, and tunnel mapping are central to understanding FDB behavior.
