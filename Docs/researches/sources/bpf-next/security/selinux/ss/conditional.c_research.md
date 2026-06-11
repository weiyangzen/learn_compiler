# Research: sources/bpf-next/security/selinux/ss/conditional.c

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/ss/conditional.c`
Purpose: implements SELinux conditional policy booleans, conditional expression evaluation, conditional AV rule parsing/serialization, and duplication logic for policy cloning.

Important symbols/configuration: `cond_evaluate_expr()` evaluates reverse-polish boolean expressions with depth limit `COND_EXPR_MAXDEPTH`; `evaluate_cond_node()` toggles `AVTAB_ENABLED` bits on true/false rule lists based on current boolean state; `cond_read_list()` builds `te_cond_avtab` from policy binary data, while `cond_policydb_dup()` clones boolean tables and conditional rules for policy duplication.

Dependencies/integration: depends on `conditional.h`, `services.h`, `avtab` search/insert helpers, and `policydb`/`hashtab` infrastructure; runtime access computation later merges `te_cond_avtab` into decisions via `cond_compute_av()` / `_xperms()`.

Risks/study notes: expression invalidity intentionally disables all affected rules; conditional type rules get extra conflict checks against both base and conditional AV tables; duplication paths are nontrivial because rule identity is represented by inserted `avtab_node *`, not standalone rule IDs.
