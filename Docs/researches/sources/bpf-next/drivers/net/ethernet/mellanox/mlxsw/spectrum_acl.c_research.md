# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl.c

Source group: `group-002580-b6d589bc1cee`
Grouped report: `Docs/researches/groups/group-002580-b6d589bc1cee_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl.c`
- Purpose: top-level ACL manager for Spectrum. It owns global ACL state, ruleset/rule lifetime, hardware action-builder helpers, periodic activity polling, and statistics collection.
- Important symbols: `struct mlxsw_sp_acl`, `struct mlxsw_sp_acl_ruleset`, and `struct mlxsw_sp_acl_rule`; rulesets are refcounted and stored in `ruleset_ht`, per-ruleset rules live in `rule_ht`; `mlxsw_sp_acl_rulei_*` helpers fill match keys and append actions; `mlxsw_sp{1,2}_acl_rulei_ops` split generation-specific mangle support.
- Dependencies/integration: delegates profile-specific behavior through `struct mlxsw_sp_acl_profile_ops` from `spectrum_acl_tcam.c`; uses AFA for action blocks, AFK for key values, flow counters/policers for stats, and flow blocks for port binding. Chain-0 singular rulesets are auto-bound to devices when the first rule is added.
- Risks: `mlxsw_sp_acl_rule_action_replace()` overwrites `rulei->act_block` in place, so ownership/lifetime of replacement AFA blocks must be correct elsewhere; mirror/sample actions require exactly one bound source; Spectrum-2 IPv6 mangle handling is stateful and order-dependent, so malformed action ordering is rejected.
- Study notes: the file is both lifecycle and policy glue. Read it together with `spectrum_acl_tcam.c`: this file decides when profile ops are invoked, while TCAM backends decide how rulesets/rules are materialized in hardware.
