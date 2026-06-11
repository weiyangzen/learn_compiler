# Research: sources/bpf-next/security/ipe/policy.h

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/policy.h`
- Purpose: defines IPE policy model types and management APIs.
- Important symbols: enums `ipe_op_type`, `ipe_action_type`, `ipe_prop_type`; `ipe_prop`, `ipe_rule`, `ipe_op_table`, `ipe_parsed_policy`, `ipe_policy`; APIs `ipe_new_policy()`, `ipe_free_policy()`, `ipe_update_policy()`, `ipe_set_active_pol()`.
- Dependencies/config: depends on kernel list/fs/types.
- Integration role: structural schema shared by parser, evaluator, audit, fs, and boot-policy loading.
- Risks/study notes: operation/property enum ordering must match parser token tables and audit name arrays; `ipe_policy.policyfs` couples data model to securityfs exposure.
