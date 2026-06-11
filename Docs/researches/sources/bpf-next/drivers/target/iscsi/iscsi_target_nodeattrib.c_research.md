# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_nodeattrib.c

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_nodeattrib.c`
- Purpose: manages per-initiator node attribute defaults and setters, including timeouts, randomization toggles, auth inheritance, and default ERL.
- Important symbols: `iscsit_set_default_node_attribues()` seeds attributes from TPG defaults; setters `iscsit_na_dataout_timeout*`, `iscsit_na_nopin_*`, `iscsit_na_random_*`, `iscsit_na_default_erl()` validate and store values.
- Dependencies: node ACL/session structures, NOP-In timer helpers, TPG defaults, and constant bounds/macros defined elsewhere.
- Integration role: backing implementation for configfs NACL attribute writes and session behavior such as DataOUT timeout retries and keepalive/NOP-In policy.
- Risks: typo-like macro name `NA_DATAOUT_TIMEOUT_MIX` is used as lower bound in code and may be intentional but is worth checking; changing `nopin_timeout` from zero re-enables timers on all logged-in connections for that ACL.
- Study notes: the only dynamic side effect in setters is NOP-In timer restart; most others are pure validation/store.
