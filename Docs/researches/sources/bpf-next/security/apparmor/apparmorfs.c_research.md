# Research: sources/bpf-next/security/apparmor/apparmorfs.c

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/apparmorfs.c`
Purpose: implements AppArmor’s userspace filesystem surface, split between `securityfs` static entries and an internal `apparmorfs` policy/introspection tree mounted behind the `policy` magic symlink.

Important symbols/configuration: `aafs_create/remove` manage dynamic dentries with `aa_common_ref` refcount plumbing; `.load/.replace/.remove` route to `policy_update`; `.access` implements transactional query commands (`label`, `labelall`, `profile`, `data`); `CONFIG_SECURITY_APPARMOR_EXPORT_BINARY` enables raw policy export, zstd decompression, raw-data dentries, and symlink generation.

Dependencies/integration: heavily couples to namespaces, labels, profiles, loaddata, policy unpacking, audit/permission checks, `securityfs`, VFS helpers, wait queues, and zstd. It is the main bridge between policy objects in memory and admin/inspection tooling in userspace.

Risks: dense lifetime/locking code across dentries/inodes/namespaces (`i_private`, `aa_common_ref`, nested namespace locks); user-controlled query buffers are parsed in-place and depend on strict NUL framing; raw-data export paths rely on runtime capability checks and decompression correctness; namespace traversal and dynamic tree updates are race-sensitive.

Study notes: trace `aa_create_aafs()` first, then `__aafs_ns_mkdir()` and `__aafs_profile_mkdir()` for tree shape; `query_label/query_data` show the ABI for `.access`; `ns_revision_*` is the revision-notify interface; raw-data handling is optional and materially changes the filesystem ABI.
