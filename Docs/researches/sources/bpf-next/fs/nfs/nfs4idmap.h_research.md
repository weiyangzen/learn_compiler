# Research: sources/bpf-next/fs/nfs/nfs4idmap.h

Source group: `group-003612-6087c457c97d`
Grouped report: `Docs/researches/groups/group-003612-6087c457c97d_research.md`

## `sources/bpf-next/fs/nfs/nfs4idmap.h`
Purpose: public header for the NFSv4 idmapping module.

Important symbols/configuration:
- Lifecycle API: `nfs_idmap_init`, `nfs_idmap_quit`, `nfs_idmap_new`, `nfs_idmap_delete`.
- `nfs_fattr_*` helpers for owner/group string handling.
- Mapping API for both directions and numeric fast-path helper `nfs_map_string_to_numeric`.
- `extern unsigned int nfs_idmap_cache_timeout`.

Dependencies:
- Minimal by design: forward declarations keep it independent of larger NFS headers.
- Includes `uapi/linux/nfs_idmap.h` for message formats/constants.

Integration role: shared interface between idmap implementation and other NFSv4 code that needs owner/group name handling.

Risks:
- Small file, but its forward-declaration style means callers must include other headers for full struct definitions where needed.
- Cache-timeout extern implies behavior may be tuned elsewhere, not here.

Study notes: use this as the API summary for `nfs4idmap.c`; almost all behavior is implemented there.
