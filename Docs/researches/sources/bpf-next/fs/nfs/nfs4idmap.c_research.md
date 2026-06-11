# Research: sources/bpf-next/fs/nfs/nfs4idmap.c

Source group: `group-003612-6087c457c97d`
Grouped report: `Docs/researches/groups/group-003612-6087c457c97d_research.md`

## `sources/bpf-next/fs/nfs/nfs4idmap.c`
Purpose: NFSv4 UID/GID <-> owner/group name mapping, including modern keyring-based lookup and legacy rpc_pipe upcall fallback.

Important symbols/configuration:
- Public mapping helpers: `nfs_map_name_to_uid`, `nfs_map_group_to_gid`, `nfs_map_uid_to_name`, `nfs_map_gid_to_group`, `nfs_map_string_to_numeric`.
- `nfs_fattr_init_names`, `nfs_fattr_free_names`, `nfs_fattr_map_and_free_names` tie owner/group strings in `nfs_fattr` to numeric IDs.
- Global key infrastructure: `key_type_id_resolver`, `key_type_id_resolver_legacy`, `id_resolver_cache`.
- Per-client state: `struct idmap`, created by `nfs_idmap_new` and destroyed by `nfs_idmap_delete`.
- Legacy path uses `rpc_pipe` and `idmap_msg` transport with `nfs_idmap_legacy_upcall`, `idmap_pipe_downcall`, and request-key completion.

Dependencies:
- Linux keyring/request-key subsystem.
- RPC pipe filesystem.
- User namespaces; `idmap_userns()` decides mapping context.
- Tracing hooks `trace_nfs4_map_*`.

Integration role: `nfs4client.c` creates/deletes the per-client idmap during client setup/teardown. Attribute decode paths elsewhere can store owner/group strings in `nfs_fattr` and resolve them through this module.

Risks:
- Two lookup paths coexist: direct `id_resolver` keys and legacy pipe upcalls. Fallback behavior and auth key completion are subtle.
- User namespace correctness matters for `make_kuid`/`make_kgid` and munged reverse mapping.
- The legacy pipe path allows only one outstanding upcall per `idmap` (`idmap_upcall_data`), enforced manually.

Study notes: focus on the modern path first: `nfs_idmap_request_key` -> `nfs_idmap_get_key` -> public mapping helper. Then read the legacy pipe path as a compatibility layer.
