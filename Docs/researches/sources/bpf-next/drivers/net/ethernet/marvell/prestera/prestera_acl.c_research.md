# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_acl.c

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_acl.c`
- Purpose: Prestera ACL engine implementation: rulesets, VTCAM allocation/reuse, rule entry deduplication, counter/policer/jump action construction, and block/port binding.
- Important symbols: `struct prestera_acl`, `prestera_acl_ruleset`, `prestera_acl_rule_entry`, `prestera_acl_vtcam`; public flow is `prestera_acl_ruleset_get()/offload()/bind()` plus `prestera_acl_rule_create()/add()/del()`.
- Dependencies: `rhashtable`, `idr`, hardware operations from `prestera_hw.h`, flow blocks from `prestera_flow.h`, counter subsystem, and ACL definitions from `prestera_acl.h`.
- Integration role: maps Linux offloaded flow rules into Prestera hardware VTCAM entries and shared action objects while tracking ruleset lifetimes per flow block and chain.
- Risks: many shared resources are refcounted across rules, rulesets, VTCAMs, and counters; mistakes here leak hardware objects or double-release them. VTCAM reuse falls back to a “fit existing keymask” heuristic when creation fails, which is subtle and important.
- Study notes: distinguish three layers: ruleset lifecycle, rule lifecycle, and deduplicated hardware rule-entry lifecycle.
