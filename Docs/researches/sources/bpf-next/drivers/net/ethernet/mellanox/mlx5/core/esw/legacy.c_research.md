# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/legacy.c

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/legacy.c`
Purpose: legacy-mode eswitch datapath management: FDB/VEPA table setup, VF event enablement, per-vport ACL setup, drop-stat queries, and legacy-only configuration knobs such as VLAN, spoof check, trust, and rate. Important symbols are `esw_legacy_enable()/disable()`, legacy FDB/VEPA table constructors, `_mlx5_eswitch_set_vepa_locked()`, `esw_legacy_vport_acl_setup()/cleanup()`, and policy setters like `mlx5_eswitch_set_vport_vlan()` / `..._spoofchk()`; dependencies include legacy ACL headers, eswitch state lock/mode checks, flow-group creation, vport stats/counters, and QoS. Integration role is the SR-IOV legacy control/data plane alternative to switchdev/offloads mode; risks are many mode-guarded behaviors, duplicated `MLX5_LEGACY_SRIOV_VPORT_EVENTS` macro also present in `legacy.h`, and mutable vport policy that may trigger ACL reprogramming under lock.
