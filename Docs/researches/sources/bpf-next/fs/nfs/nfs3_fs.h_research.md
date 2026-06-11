# Research: sources/bpf-next/fs/nfs/nfs3_fs.h

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/nfs3_fs.h`
Header for NFSv3-specific filesystem entry points. It declares ACL helpers under `CONFIG_NFS_V3_ACL`, server creation/clone functions, and exports `nfs_v3`. Integration role: narrow contract between common code and NFSv3-specific implementation files such as `nfs3acl.c`, `nfs3client.c`, and `nfs3super.c`. Risks/study notes: ACL support compiles away to stubs/`NULL`, so callers must tolerate capability-dependent behavior.
