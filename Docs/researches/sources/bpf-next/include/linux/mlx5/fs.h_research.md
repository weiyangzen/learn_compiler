# Research: sources/bpf-next/include/linux/mlx5/fs.h

Source group: `group-003785-dbb7fdc68081`
Grouped report: `Docs/researches/groups/group-003785-dbb7fdc68081_research.md`

## `sources/bpf-next/include/linux/mlx5/fs.h`
- Purpose: primary flow steering API header, defining namespaces, flow tables/groups/rules, destinations, actions, counters, header modification, packet reformat, and root-namespace utilities.
- Important symbols/configuration: `enum mlx5_flow_namespace_type` and `enum fs_flow_table_type` define the steering topology. `struct mlx5_flow_table_attr`, `struct mlx5_flow_spec`, `struct mlx5_flow_destination`, and `struct mlx5_flow_act` are the core rule-building data structures. `MLX5_FLOW_CONTEXT_ACTION_*` and table flags (`MLX5_FLOW_TABLE_*`) expose hardware action and table-mode bits. `MLX5_DECLARE_FLOW_ACT` provides a forward-destination default initializer.
- Dependencies: includes `driver.h` and `mlx5_ifc.h`; uses many opaque mlx5 steering objects plus RDMA/IB-related counter types.
- Integration role: shared steering contract for NIC RX/TX, eswitch ingress/egress/FDB, sniffer, RDMA, IPsec, MACsec, LAG demux, and related offload pipelines.
- Risks: many APIs imply ownership/lifetime rules not expressed by the types alone (`modify_hdr`, `pkt_reformat`, counters, flow groups, flow tables). The destination structure uses a tagged union, so type/value mismatches are easy. There is an apparent interface/comment tension: the comment above `mlx5_add_flow_rules()` says “Single destination per rule” while the function accepts `dest` plus `num_dest`, so readers need implementation context before assuming semantics.
- Study notes: read this as a layered model: namespace -> flow table -> flow group -> flow rule. The leftover-table helper, auto-grouping attributes, and explicit support for reformat/crypto/ASO actions show where policy is pushed into table creation versus per-rule actions.
