# Research: sources/bpf-next/kernel/crash_dump_dm_crypt.c

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/crash_dump_dm_crypt.c`
Purpose: capture dm-crypt keys into crash-kernel memory during kexec load, and restore/reuse them through configfs and keyrings in crash-dump scenarios.

Important symbols/configuration:
- `struct dm_crypt_key` and `struct keys_header` define the serialized format.
- `dm_crypt_keys_addr` is boot-param controlled via `early_param("dmcryptkeys", ...)`.
- Main paths: `crash_load_dm_crypt_keys()`, `restore_dm_crypt_keys_to_thread_keyring()`, `build_keys_header()`.
- Configfs subsystem `crash_dm_crypt_keys` exposes per-key `description` plus group attributes `count`, `reuse`, and `restore`.

Dependencies/integration:
- Integrates with kernel keyrings (`request_key`, `lookup_user_key`, `key_create_or_update`), crash image buffers, oldmem reads, and configfs.
- Uses arch crash-resource protect/unprotect helpers when reading from reserved crash memory.

Risks:
- Global mutable state (`key_count`, `keys_header`, `is_dm_key_reused`, `restore`) is not obviously serialized here.
- `config_keys_make_item()` checks `key_count > KEY_NUM_MAX`, so the visible code permits creation when `key_count == KEY_NUM_MAX`.
- `restore_dm_crypt_keys_to_thread_keyring()` consumes `keyring_ref` via `add_key_to_keyring()`, so reuse assumptions around the ref are subtle.

Study notes:
- Separate the two modes: normal kernel loads keys into the crash image; kdump kernel restores or reuses them.
- Configfs drives the whole workflow; `build_keys_header()` walks child items and resolves descriptions into real key payloads.
