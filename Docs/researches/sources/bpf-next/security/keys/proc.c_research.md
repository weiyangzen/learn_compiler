# Research: sources/bpf-next/security/keys/proc.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/proc.c`
- Purpose: exposes `/proc/keys` and `/proc/key-users` views over the key database.
- Important symbols/config: `key_proc_init()`, `proc_keys_*`, `proc_key_users_*`, `proc_keys_show()`, `proc_key_users_show()`.
- Dependencies: walks global RB trees `key_serial_tree` and `key_user_tree`, filters through user namespace mappings, and checks view permission with `key_task_permission()` plus possession detection via `search_cred_keyrings_rcu()`.
- Integration role: diagnostic/observability surface for system-wide keys and per-user quota usage.
- Risks: proc output intentionally hides non-mapped UIDs and non-viewable keys; lock discipline is important because iteration holds `key_serial_lock` or `key_user_lock`; displayed timeout/state fields are derived live and can race with mutation.
- Study notes: `proc_keys_show()` is a good compact summary of key state flags, permissions, and possession semantics; it also shows how procfs presentation depends on namespace ID munging.
