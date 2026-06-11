# Research: sources/bpf-next/security/keys/keyring.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/keyring.c`
- Purpose: core keyring implementation: keyring key type definition, keyring indexing, lookup, linking/unlinking/moving, restriction handling, and GC support.
- Important symbols/config: `key_type_keyring`, `KEYRING_SEARCH_MAX_DEPTH`, assoc-array helpers, `key_set_index_key()`, `keyring_search_rcu()`, `key_link()`, `key_move()`, `keyring_restrict()`, `find_keyring_by_name()`. Network-domain tagging depends on `KEY_TYPE_NET_DOMAIN`.
- Dependencies: relies on assoc-array APIs, permission checks via `key_task_permission()`, time/state checks via `key_validate()`, notification hooks, quota accounting, and per-namespace keyring name lists.
- Integration role: this is the main storage/search engine for keyring contents and the enforcement point for cycle detection, link restrictions, and recursive search semantics used by `process_keys.c`, `request_key.c`, and `keyctl.c`.
- Risks: cycle prevention is split across link-time and restriction-time paths and depends on lock ordering (`keyring_serialise_link_lock`, `keyring_serialise_restrict_sem`); search depth is capped at 6, with optional `-ELOOP`; direct-lookup hashing and subtype-bit tagging are correctness-critical low-level mechanisms.
- Study notes: understand the assoc-array key layout first (`hash`, `x`, `type`, `domain_tag`, description tail); then trace `search_nested_keyrings()` because most search semantics and error precedence originate there.
