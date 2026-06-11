# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_flex_actions.c

Source group: `group-002580-b6d589bc1cee`
Grouped report: `Docs/researches/groups/group-002580-b6d589bc1cee_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_flex_actions.c`
- Purpose: Spectrum-specific adapter between generic ACL flex-action encoding and concrete hardware resources such as KVDL action sets, mirror/span sessions, policers, counters, and samplers.
- Important symbols: `mlxsw_sp_act_kvdl_set_add()` allocates non-inline action sets in KVDL and writes `PEFA`; `mlxsw_sp_act_kvdl_fwd_entry_add()` writes `PPBS`; `mlxsw_sp_act_mirror_add/del()` and sampler helpers acquire/release SPAN resources; `mlxsw_sp{1,2}_act_afa_ops` publish generation-specific capabilities.
- Dependencies/integration: consumed by `mlxsw_afa_create()` in `mlxsw_sp_afa_init()`; hooks into KVDL, flow counters, policers, span, and sampling subsystems. Spectrum-2 sets `.dummy_first_set = true`, matching its action-set handling.
- Risks: resource pairing is strict; failures after partial acquisition must unwind in the right order; Spectrum-1 exposes unsupported operations by returning `-EOPNOTSUPP`; activity queries for action sets only exist on Spectrum-2 via `PEFA` query.
- Study notes: the main conceptual split is inline first action set vs KVDL-resident follow-on sets. That distinction propagates into TCAM programming elsewhere.
