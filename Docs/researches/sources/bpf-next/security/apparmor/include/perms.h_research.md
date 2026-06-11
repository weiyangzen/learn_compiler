# Research: sources/bpf-next/security/apparmor/include/perms.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/perms.h`
Purpose: canonical permission-bit definitions, `struct aa_perms`, accumulation helpers, and permission/audit APIs.

Important symbols/configuration: file/domain/network-related `AA_MAY_*` bits; `AA_X_*`-adjacent exec bits live elsewhere but combine with these; `aa_perms_accum()` vs `aa_perms_accum_raw()` differ materially; `aa_check_perms()` is the central evaluator after DFA lookup.

Dependencies/integration: every mediator builds or consumes `aa_perms`.

Risks: overlapping bit reuse (`AA_LINK_SUBSET` overlays `AA_MAY_LOCK`) and accumulation semantics are easy to misread; allow/deny/audit/quiet/kill fields are intentionally not independent.

Study notes: `allperms`/`nullperms` are important sentinels in multi-profile aggregation.
