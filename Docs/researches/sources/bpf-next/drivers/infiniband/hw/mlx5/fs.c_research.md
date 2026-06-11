# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/fs.c

Source group: `group-001998-a3a7b5ff4adf`
Grouped report: `Docs/researches/groups/group-001998-a3a7b5ff4adf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/fs.c`
- Purpose: mlx5 flow-steering implementation for classic verbs flows and mlx5-specific raw flow matcher/action APIs, including counters and steering anchors.
- Important symbols: `parse_flow_attr()` translates `ib_flow_spec` into mlx5 match structures; `get_flow_table()` / `_get_flow_table()` lazily create per-priority flow tables in multiple namespaces; `mlx5_ib_create_flow()` handles classic flow creation; `raw_fs_rule_add()` plus `MLX5_IB_METHOD_CREATE_FLOW` handle matcher-based raw flow API; `mlx5_ib_fs_add_op_fc()` and friends manage optional-counter flow rules; steering-anchor helpers create unmanaged helper tables/rules for shared FT references.
- Dependencies/config: RDMA uverbs flow APIs, mlx5 flow-table namespaces/helpers, eswitch/representor support, DEVX objects as destinations/counters, flow action allocators for modify-header and packet-reformat, and many capability bits (`MLX5_CAP_FLOWTABLE*`, advanced RDMA caps, shared-object support).
- Integration role: central policy layer mapping RDMA flow abstractions and mlx5 direct steering abstractions onto firmware flow tables/rules across NIC RX/TX, FDB, RDMA RX/TX, and RDMA transport namespaces.
- Risks: capability gating is dense and namespace-specific; destination validation differs by namespace and can be security-sensitive; counter/per-QP sharing logic spans multiple tables and xarrays; anchor lifetime is intentionally longer than user object lifetime, so cleanup behavior is non-obvious.
- Study notes: there are effectively two APIs here: legacy `ib_flow_attr` flows and newer matcher/action/raw flows; multicast handling affects table priority choice; some flow actions use `IB_FLOW_ACTION_UNSPECIFIED` with mlx5-private subtypes for modify-header/decap/reformat.
