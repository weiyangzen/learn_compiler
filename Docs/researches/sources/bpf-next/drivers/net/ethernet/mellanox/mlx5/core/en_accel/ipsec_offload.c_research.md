# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_offload.c

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_offload.c`
- Purpose: hardware-object layer for IPsec SA contexts and ASO-based event/query handling.
- Important symbols: `mlx5_ipsec_device_caps()` synthesizes driver-visible capability bits from mlx5 HCA features; `mlx5_ipsec_create_sa_ctx()/free_sa_ctx()` manage encryption key plus IPsec general object; `mlx5e_ipsec_aso_query()` issues ASO WQEs to read/modify runtime SA state.
- Dependencies: mlx5 command interface, DEK/encryption-key helpers, ASO engine, capability macros, event notifier path, and IPsec attr/state definitions from `ipsec.h`.
- Integration role: this file is the hardware backend used by higher-level IPsec control code to create contexts and react to ESN/lifetime events.
- Risks: object modification only supports certain bitmasks and queries first to discover support; ASO query/update requires holding `x->lock` and serializes through a global ASO lock; lifetime math is subtle and split between control-plane initialization and event-time adjustments.
- Study notes: packet offload uses ASO registers for replay/ESN/lifetime state; object-change EQ events are turned into workqueue tasks that query ASO and then possibly mutate SW/HW state.
