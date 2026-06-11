# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec.c

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec.c`
- Purpose: top-level mlx5e IPsec integration with Linux XFRM: state/policy validation, SA/policy object creation/destruction, workqueue-driven updates, netevent handling, and netdevice feature exposure.
- Important symbols: `mlx5e_xfrm_add_state()/del/free_state()` and `mlx5e_xfrm_add_policy()/del/free_policy()` implement `xfrmdev_ops`; `mlx5e_ipsec_build_accel_xfrm_attrs()` translates `xfrm_state` into mlx5 hardware attrs; `mlx5e_xfrm_update_stats()` pulls per-SA counters back into XFRM stats.
- Dependencies: XFRM core, crypto AEAD/geniv internals, mlx5 eswitch/IPsec FS helpers, ASO/lifetime logic, netevent notifier, and workqueues/xarrays.
- Integration role: this is the main OS-facing IPsec control plane for mlx5e, mediating between XFRM objects and lower-level hardware flow/context creation.
- Risks: validation surface is large and capability-dependent; several paths manipulate eswitch global block counters and must unwind correctly; asynchronous work updates ESN/MAC/drop state after SA creation.
- Study notes: packet-offload tunnel mode depends on extra encap checks and may be blocked dynamically; acquire-flow temporary SAs are special-cased and skip most hardware setup.
