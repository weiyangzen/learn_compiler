# Research: sources/bpf-next/security/keys/process_keys.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/process_keys.c`
- Purpose: manages per-thread, per-process, session, user, and user-session keyrings attached to credentials and tasks.
- Important symbols/config: `root_key_user`, `look_up_user_keyrings()`, `install_*_keyring*_to_cred()`, `search_cred_keyrings_rcu()`, `search_process_keyrings_rcu()`, `lookup_user_key()`, `join_session_keyring()`, `key_change_session_keyring()`.
- Dependencies: credential mutation via `prepare_creds()/commit_creds()`, namespace register keyrings, `keyring_search_rcu()`, `find_keyring_by_name()`, request-key auth payloads, and key permission/validation helpers.
- Integration role: this file defines the keyring search order and special-ID resolution, so it is the bridge between process credentials and the generic keyring engine.
- Risks: `lookup_user_key()` is complex and mixes key creation, special IDs, possession probing, construction waiting, partial lookup, and permission checks; retry-after-cred-change logic (`reget_creds`) is subtle; session keyring replacement for a parent task has strict ownership/threading conditions.
- Study notes: study `lookup_user_key()` carefully; most higher-level syscall behavior depends on its special-keyring semantics and error shaping. Then read `search_process_keyrings_rcu()` for default search precedence.
