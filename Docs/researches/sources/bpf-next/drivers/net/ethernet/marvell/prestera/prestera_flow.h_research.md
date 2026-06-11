# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_flow.h

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_flow.h`
- Purpose: shared flow-block data structures and entry point for TC block setup.
- Important symbols: `struct prestera_flow_block_binding` tracks bound port and `span_id`; `struct prestera_flow_block` stores ACL ruleset, templates, matchall priority range, rule count, and ingress direction.
- Dependencies: includes `<net/flow_offload.h>` and forward-declares Prestera switch/port and ACL ruleset types.
- Integration role: internal contract between flow dispatch (`prestera_flow.c`) and classifier backends (`flower`, `matchall`, `span`, ACL code).
- Risks: structure fields like `ruleset_zero`, `rule_count`, and `mall` are shared mutable state without encapsulation.
- Study notes: the `mall` sub-struct is the only persistent matchall state here; flower template state lives in `template_list`.
