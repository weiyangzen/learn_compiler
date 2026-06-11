# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_flower.c

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_flower.c`
- Purpose: translates TC flower classifier rules and actions into Spectrum ACL rulesets/rules, including rule creation, destruction, stats, and template lifecycle.
- Important symbols: `mlxsw_sp_flower_parse()` is the central key/action parser; helper parsers cover metadata, IPv4/IPv6 addresses, ports, TCP flags, IP TOS/TTL, VLAN, and port ranges. `mlxsw_sp_flower_parse_actions()` maps `FLOW_ACTION_*` entries to ACL action builders such as `mlxsw_sp_acl_rulei_act_drop()`, `_jump()`, `_fwd()`, `_mangle()`, `_police()`, `_sample()`.
- Configuration and constraints: only a fixed dissector key set is accepted; TCP/UDP L4 keys require matching `ip_proto`; VLAN ID matching is blocked on egress; drop/redirect/mirror/sample/police combinations have explicit ordering and multiplicity limits; policers only support drop-on-exceed, limited conform actions, byte-rate policing, and power-of-two bursts.
- Dependencies: Linux TC/flow dissector APIs, `mlxsw_sp_acl_*` rule/ruleset APIs, port-range register allocator, policer code, and flow-block binding state. `mlxsw_sp_flower_mall_prio_check()` coordinates with matchall priorities from `spectrum_matchall.c`.
- Integration role: this is the switchdev offload boundary for flower filters, enforcing what hardware can represent before committing ACL rules.
- Risks: many failures are semantic `-EOPNOTSUPP` rejections, so behavior depends heavily on userspace rule shape; IPv6 mangling appears globally rejected via `rulei->ipv6_valid`; port-range registers and goto chain resolution introduce hidden resource dependencies.
- Study notes: follow the parse path in order: metadata/control/basic/VLAN/addresses/L4/action list, then read `mlxsw_sp_acl_rule_info` consumers to see how key elements and blockers are realized in hardware.
