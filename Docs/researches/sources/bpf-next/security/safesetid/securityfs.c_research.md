# Research: sources/bpf-next/security/safesetid/securityfs.c

Source group: `group-004199-b46b64aa2374`
Grouped report: `Docs/researches/groups/group-004199-b46b64aa2374_research.md`

## `sources/bpf-next/security/safesetid/securityfs.c`
- Purpose: userspace policy management for SafeSetID through `securityfs`.
- Important symbols: parsers/builders `parse_policy_line()`, `handle_policy_update()`, `verify_ruleset()`, RCU cleanup `release_ruleset()`, file ops for `uid_allowlist_policy` and `gid_allowlist_policy`.
- Dependencies/integration: uses `securityfs_create_dir/file`, `file_ns_capable(..., CAP_MAC_ADMIN)`, RCU pointer replacement into `safesetid_setuid_rules` / `safesetid_setgid_rules`, and per-policy mutexes for update/read serialization.
- Risks/study notes: policy format is line-based `parent:child\n`. `verify_ruleset()` treats “constrained source can transition to unconstrained target” as insecure, logs a warning, auto-inserts a self-rule for the target, and returns `-EINVAL`; caller intentionally accepts that repaired policy. Duplicate entries are rejected with `-EEXIST`.
