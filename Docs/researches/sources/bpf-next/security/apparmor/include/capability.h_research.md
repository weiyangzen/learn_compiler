# Research: sources/bpf-next/security/apparmor/include/capability.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/capability.h`
Purpose: capability mediation types and external entry points.

Important symbols/configuration: `struct aa_caps` holds allow/audit/deny/quiet/kill/extended masks; `aa_sfs_entry_caps[]` is exported for the feature tree; `aa_capable()` and `aa_profile_capget()` are the main APIs.

Dependencies/integration: included by policy structures and capability mediation code.

Risks: comments and field names reflect both legacy and extended mediation, so callers must know which path produced a decision.

Study notes: `aa_free_cap_rules()` is currently a no-op, implying capability state is embedded or freed elsewhere.
