# Research: sources/bpf-next/security/keys/persistent.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/persistent.c`
- Purpose: implements persistent per-UID keyrings and `KEYCTL_GET_PERSISTENT`.
- Important symbols/config: `persistent_keyring_expiry`, `key_create_persistent_register()`, `key_create_persistent()`, `key_get_persistent()`, `keyctl_get_persistent()`. Compiled when persistent keyrings are enabled elsewhere.
- Dependencies: uses the user namespace’s `persistent_keyring_register`, `keyring_alloc()`, `find_key_to_update()`, `lookup_user_key()`, `key_link()`, `key_set_timeout()`, and namespace capability checks.
- Integration role: provides a namespace-scoped registry of `_persistent.<uid>` keyrings and links them into caller-provided destination keyrings.
- Risks: creation and lookup race handling depends on `user_namespace->keyring_sem`; access rules differ for self UID vs privileged access; persistent keyrings are non-quota and auto-expire on non-use, which affects lifetime assumptions.
- Study notes: the flow is register lookup/create, destination keyring validation, then link-plus-timeout refresh; compare naming conventions with user/session keyrings in `process_keys.c`.
