# Research: sources/bpf-next/fs/nfsd/idmap.h

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/idmap.h`
- Purpose: declares nfsd ID-mapping init/shutdown and user/group name translation APIs used by NFSv4 ACL/owner encoding paths.
- Important symbols: `nfsd_idmap_init()`, `nfsd_idmap_shutdown()`, `nfsd_map_name_to_uid()`, `nfsd_map_name_to_gid()`, `nfsd4_encode_user()`, `nfsd4_encode_group()`.
- Dependencies/configuration: under `CONFIG_NFSD_V4`, init/shutdown are real; otherwise inline stubs return success/do nothing. Depends on `linux/nfs_idmap.h` and RPC service types.
- Integration role: header-level seam between core nfsd and the name<->id mapping subsystem.
- Risks/study notes: only declarations are visible here, but the conditional stubs show that non-v4 builds compile out the stateful idmap subsystem cleanly.
