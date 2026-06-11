# Research: sources/bpf-next/drivers/net/fddi/skfp/h/smt_p.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/smt_p.h`
- Purpose/integration: generated numeric constants for SMT parameter IDs used by parsers/builders.
- Important symbols/deps: dense list of `SMT_Pxxxx` macros, including RAF-related `SMT_P0015`..`SMT_P001D`, condition/event parameters, and ESS/SBA-only IDs gated by `#ifdef`.
- Risks/study notes: this is low-level glue rather than behavior, but code like `sm_to_para()` and RAF validation depends on exact numeric identity; since it is generated, edits should be treated as schema changes.
