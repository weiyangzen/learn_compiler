# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_flower.c

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_flower.c`
- Purpose: translates TC flower rules/templates/stats requests into Prestera ACL rulesets and hardware actions.
- Important symbols/config: `prestera_flower_parse()` accepts a narrow dissector key set (meta/control/basic/eth/IPv4/IPv6/ICMP/ports/ports-range/VLAN); `prestera_flower_parse_actions()` supports `ACCEPT`, `DROP`, `TRAP`, `POLICE`, and forward-only `GOTO`; template support caches ruleset references in `prestera_flower_template`.
- Dependencies: Prestera ACL library, flow block state, matchall priority checks, Linux flow dissector/action APIs.
- Integration role: classifier backend used by `prestera_flow.c` for `TC_SETUP_CLSFLOWER`; creates/looks up rulesets per chain index, offloads them, and updates hardware stats through ACL counters.
- Risks: IPv6 dissector key is nominally allowed in the `used_keys` mask, but the visible parser only populates IPv4 address matches; mixed/higher-order action combinations are limited; action stats require specific HW stats modes; ruleset/template reference management is easy to leak or mismatch.
- Study notes: meta ingress-ifindex matching is translated into internal `SYS_PORT` and `SYS_DEV` ACL keys, so offload is tightly coupled to Prestera hardware key layout. Priority ordering is constrained relative to matchall rules.
