# Research: sources/bpf-next/security/apparmor/include/policy.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/policy.h`
Purpose: main policy/profile/ruleset data model and policy-management API.

Important symbols/configuration: `struct aa_policydb`, `struct aa_ruleset`, `struct aa_attachment`, `struct aa_profile`; profile mode macros; policy-management entry points like `aa_replace_profiles()` and `aa_remove_profiles()`; mediation helpers `RULE_MEDIATES*`.

Dependencies/integration: this is the central type hub for mediation, filesystem exposure, loading/unpacking, and label composition.

Risks: profiles embed variable-length labels/rule vectors; many helpers rely on profile staleness/newest semantics; attachment and DFA structures encode much of the execution behavior indirectly.

Study notes: `profile_unconfined()` means mode-based unconfined, distinct from broader label/subset concepts.
