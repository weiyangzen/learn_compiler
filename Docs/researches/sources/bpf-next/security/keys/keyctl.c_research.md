# Research: sources/bpf-next/security/keys/keyctl.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/keyctl.c`
- Purpose: main userspace entrypoints for key management syscalls, including `add_key`, `request_key`, and the `keyctl()` opcode dispatcher.
- Important symbols/config: `KEY_MAX_DESC_SIZE`, `keyrings_capabilities[]`, `key_get_type_from_user()`, and many `keyctl_*` helpers for update/revoke/invalidate/link/search/read/chown/setperm/instantiate/reject/watch/capabilities. Capability bits are compiled from `CONFIG_PERSISTENT_KEYRINGS`, `CONFIG_KEY_DH_OPERATIONS`, `CONFIG_ASYMMETRIC_KEY_TYPE`, `CONFIG_BIG_KEYS`, and `CONFIG_KEY_NOTIFICATIONS`.
- Dependencies: heavily uses `lookup_user_key()`, `key_create_or_update()`, `request_key_and_link()`, `keyring_search()`, `key_link()/key_unlink()/key_move()`, `wait_for_key_construction()`, LSM hooks, credential helpers, and key type methods such as `read`, `asym_query`, `asym_eds_op`, `asym_verify_signature`.
- Integration role: this file is the ABI surface for keyrings; it translates user buffers and opcodes into the internal key subsystem and optional features like persistent keyrings, DH, public-key ops, and watch queues.
- Risks: many paths mix permission overrides (`KEY_AUTHTOKEN_OVERRIDE`, `KEY_SYSADMIN_OVERRIDE`) and partial lookup flags, so behavior depends on subtle state/authority combinations; user-copy and temporary buffer sizing are defensive but spread across many handlers; `KEY_FLAG_KEEP` special cases are important to avoid unexpected administrative operations.
- Study notes: follow `lookup_user_key()` semantics before reading any individual operation; the common instantiation path is `keyctl_assume_authority()` plus `keyctl_instantiate_key_common()` or `keyctl_reject_key()`; the `keyctl()` switch is the syscall opcode map.
