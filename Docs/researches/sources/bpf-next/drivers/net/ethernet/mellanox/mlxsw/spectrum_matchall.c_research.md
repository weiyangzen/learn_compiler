# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_matchall.c

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_matchall.c`
- Purpose: offloads TC matchall rules for mirror and sample actions on bound ports/blocks.
- Important symbols: `mlxsw_sp_mall_replace()`, `mlxsw_sp_mall_destroy()`, `mlxsw_sp_mall_port_bind/unbind()`, `mlxsw_sp_mall_prio_get()`, plus generation-specific `mlxsw_sp{1,2}_mall_ops`.
- Configuration and constraints: only one action per rule; only chain 0; only non-mixed ingress/egress blocks; protocol must be `ETH_P_ALL`; supported actions are `FLOW_ACTION_MIRRED` and `FLOW_ACTION_SAMPLE`. Priority ordering is coordinated against flower rules so ingress matchall must stay before flower and egress after flower.
- Dependencies: flow block binding state, SPAN infrastructure, sample trigger configuration, mirror/sample register programming, and `mlxsw_sp_flower_prio_get()`.
- Integration role: represents the lower-complexity “matchall” class of TC offload, with per-port application and rollback across all block bindings.
- Risks: rollback is manual across already-bound ports; sample implementation differs by ASIC generation, so behavior and resource failure modes differ substantially. `kfree_rcu()` for mall entries implies asynchronous lifetime because sampled packets may still reference state.
- Study notes: compare Spectrum-1 sampling (`MPSC` rate register, ingress only) with Spectrum-2 sampling (SPAN-to-CPU session); the common block bookkeeping is shared.
