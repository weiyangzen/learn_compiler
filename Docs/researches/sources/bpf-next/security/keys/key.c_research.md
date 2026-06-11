# Research: sources/bpf-next/security/keys/key.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/key.c`
- Purpose: central implementation of key object allocation, quotas, serial assignment, instantiation, update, revocation, invalidation, lookup, key-type registration, and core create/update APIs.
- Important symbols: globals `key_jar`, `key_serial_tree`, quota knobs, `key_user_lookup()/put()`, `key_alloc_serial()`, `key_alloc()`, `key_payload_reserve()`, `__key_instantiate_and_link()`, `key_instantiate_and_link()`, `key_reject_and_link()`, `key_put()`, `key_lookup()`, `key_type_lookup()/put()`, `__key_create_or_update()`, `key_create_or_update()`, `key_create()`, `key_update()`, `key_revoke()`, `key_invalidate()`, `generic_key_instantiate()`, `register_key_type()`, `unregister_key_type()`, `key_init()`.
- Dependencies/config: key internals, security hooks, RB trees, quotas, RCU-style payload publication, and request-key/keyring helpers.
- Integration role: ownership and lifecycle hub for all key types and keyrings in the subsystem.
- Risks/study notes: quotas are tracked per `key_user`; serials are randomized then inserted into an RB tree; instantiation is serialized by `key_construction_mutex`; many APIs transfer subtle ownership/locking obligations, especially around preparsed payloads and linked key creation.
