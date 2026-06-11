# Research: sources/bpf-next/fs/nfs/nfs3acl.c

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/nfs3acl.c`
Implements NFSv3 ACL fetch/set/list support and cache coordination. Key symbols are the race-free cache helpers (`nfs3_prepare_get_acl`, `nfs3_complete_get_acl`, `nfs3_abort_get_acl`), `nfs3_get_acl()`, internal `__nfs3_proc_setacls()`, public `nfs3_proc_setacls()`/`nfs3_set_acl()`, and `nfs3_listxattr()`. Dependencies include the NFS ACL RPC extension (`client_acl`, `ACLPROC3_*`), posix ACL helpers, inode revalidation/refresh, page allocation for XDR buffers, and ACL cache invalidation. Integration role: hooks into inode operations and xattr-style ACL exposure for NFSv3 mounts when the server advertises ACL capability. Risks/study notes: ACL fetch/set can dynamically disable ACL capability on `-EPFNOSUPPORT`/`-EPROTONOSUPPORT`; setters may allocate extra pages for large ACL payloads; `nfs3_proc_setacls()` treats `-EOPNOTSUPP` as success, so higher layers silently degrade when the extension is absent.
