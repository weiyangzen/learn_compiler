# Research: sources/bpf-next/security/keys/permission.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/permission.c`
- Purpose: central permission and validity checks for keys.
- Important symbols/config: `key_task_permission()` maps `enum key_need_perm` to permission bits and then defers to `security_key_permission()`; `key_validate()` checks invalidated, revoked/dead, and expired states.
- Dependencies: credential fields `fsuid`, `fsgid`, group membership, possessor bit handling from `key_ref_t`, and LSM hooks.
- Integration role: shared enforcement layer used throughout lookup, search, and keyctl operations.
- Risks: `KEY_NEED_UNLINK`, `KEY_SYSADMIN_OVERRIDE`, `KEY_AUTHTOKEN_OVERRIDE`, and `KEY_DEFER_PERM_CHECK` bypass bitmask logic and go straight to the LSM; possession permissions are additive, so callers must preserve the possession bit correctly.
- Study notes: this file is short but foundational; pair it with `lookup_user_key()` and `search_process_keyrings_rcu()` to understand why the same key can be accessible or denied depending on possession context.
