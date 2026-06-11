# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/qp.c

Source group: `group-002552-11e7bfb0c786`
Grouped report: `Docs/researches/groups/group-002552-11e7bfb0c786_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/qp.c`
- Purpose: queue-pair lifecycle management, including state transitions, QP number reservation, ICM mapping, lookup/reference tracking, special-QP configuration, and selective runtime updates.
- Important symbols: `mlx4_qp_modify()` wraps the QP state machine defined in `__mlx4_qp_modify()`; `mlx4_qp_reserve_range()/release_range()` allocate QPNs with zone-aware policy; `mlx4_qp_alloc()/remove()/free()/lookup()` manage in-memory QP objects and radix-tree registration; `mlx4_update_qp()` programs supported update attributes; `mlx4_init_qp_table()` builds reserved regions and allocation zones.
- Configuration/state: QP transitions map `(cur_state,new_state)` to firmware opcodes. Multi-function mode sends reserve/map/free commands to firmware instead of touching local tables. Special handling exists for master qp0/proxy qp0 activity tracking, BF-safe QPN allocation (`MLX4_BF_QP_SKIP_MASK`), and A0/RSS/raw Ethernet sub-zones.
- Dependencies: mailbox commands (`QUERY_QP`, `UPDATE_QP`, `CONF_SPECIAL_QP`, transition opcodes), table allocators for QP/AUXC/ALTC/RDMARC/CMPT, zone allocator and bitmaps, radix tree/refcount/completion primitives, and device capability fields such as reserved QP regions and steering mode.
- Integration role: this is the allocator/control plane for queue pairs consumed by RDMA, Ethernet steering, proxy/tunnel special QPs, and firmware-managed transport objects. `profile.c` provides the underlying table sizes and bases.
- Risks: QP numbering policy is subtle and capability-driven; wrong reserved-region math would corrupt steering/special QP spaces. ICM allocation must succeed across five backing tables or unwind cleanly. The radix tree is keyed by `qpn & (num_qps - 1)`, so correctness depends on `num_qps` being power-of-two and callers using valid QPN space.
- Study notes: study in order: transition opcode matrix, reserve/map/free split between native and mfunc, then zone construction in `mlx4_create_zones()`. The BF-specific zone logic is the most non-obvious part and exists to keep bits 6 and 7 clear for BF-capable Ethernet QPs.
