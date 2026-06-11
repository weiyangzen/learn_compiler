# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_cq.c

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_cq.c`
- Purpose: Ethernet-specific CQ wrapper layer that allocates HW queue resources, binds generic mlx4 CQs to RX/TX/XDP rings, and wires in NAPI and IRQ affinity.
- Important symbols/configuration: `mlx4_en_create_cq()`, `mlx4_en_activate_cq()`, `mlx4_en_deactivate_cq()`, `mlx4_en_destroy_cq()`, `mlx4_en_set_cq_moder()`, and `mlx4_en_arm_cq()`.
- Dependencies/integration: uses `mlx4_alloc_hwq_res()` from `alloc.c`, generic CQ APIs from `cq.c`, EQ assignment helpers, and netdev NAPI helpers; RX CQs may dynamically acquire EQ vectors, TX CQs reuse RX vectoring.
- Risks/study notes: CQ vector `num_comp_vectors` is used as an invalid/sentinel value before assignment; RX and TX timestamp enablement is derived from `hwtstamp_config`; NUMA node is temporarily overridden around HWQ allocation, so locality and restoration matter.
