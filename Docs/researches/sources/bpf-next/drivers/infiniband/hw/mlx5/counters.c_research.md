# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/counters.c

Source group: `group-001997-eb755accd2fe`
Grouped report: `Docs/researches/groups/group-001997-eb755accd2fe_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/counters.c`
Purpose: mlx5 RDMA counters subsystem. It allocates/query hardware q_counters, congestion/ext counters, optional per-operation flow counters, and RDMA-core counter objects, including per-QP binding.

- Important symbols: `mlx5_ib_counters_init()/cleanup()`, `mlx5_ib_get_hw_stats()`, `mlx5_ib_counter_bind_qp()/unbind_qp()/dealloc()`, `mlx5_ib_modify_stat()`, `mlx5_ib_flow_counters_set_data()`, `mlx5_ib_get_counters_id()`, `mlx5r_is_opfc_shared_and_in_use()`.
- Configuration/details: counter sets are assembled dynamically from capability bits such as `out_of_seq_cnt`, `retransmission_q_counters`, `enhanced_error_q_counters`, `roce_accl`, `cc_query_allowed`, `rx_icrc_encapsulated_counter`, and flow-table support for opcode matching. Switchdev/vport mode materially changes which counters are exposed.
- Dependencies: RDMA core stats/counter APIs, mlx5 firmware q_counter commands, mlx5 flow counters (`mlx5_fc_*`), eswitch/vport helpers, flow-steering helpers from `ib_rep.h`/`qp.h`.
- Integration role: exports both standard device/port stats and programmable counters bound to QPs/flows. It is the accounting bridge across RDMA core, mlx5 q_counter hardware, and flow-steering-based op counters.
- Risks: many mode combinations: normal vs switchdev vs representor, port vs device, q_counter vs flow counter vs op counter. Shared flow-counter reuse for packet/byte pairs is subtle. Description/index data copied from userspace for flow counters needs consistent lifetime and bounds handling.
- Study notes: read in three slices: static counter catalog construction, hardware stats query path, then RDMA counter object lifecycle/binding. `get_counters()` is the key port-mode selector.
