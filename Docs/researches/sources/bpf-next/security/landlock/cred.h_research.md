# Research: sources/bpf-next/security/landlock/cred.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/cred.h`
Purpose: defines the Landlock credential blob and helpers for reading/copying current or task domain state. Important symbols: `struct landlock_cred_security` with `domain`, audit-only `domain_exec`, and `log_subdomains_off`; helpers `landlock_cred()`, `landlock_cred_copy()`, `landlock_get_current_domain()`, `landlock_get_task_domain()`, `landlocked()`, and `landlock_get_applicable_subject()`. Dependencies: `access.h`, `limits.h`, `ruleset.h`, `setup.h`, RCU/cred headers. Integration role: primary attachment point from kernel creds into Landlock policy state and per-request “does this domain handle any of these rights?” filtering. Risks/study notes: `landlock_get_applicable_subject()` scans layers newest-to-oldest and returns the youngest handling layer; callers relying on that layering should preserve ordering semantics when adding new access classes.
