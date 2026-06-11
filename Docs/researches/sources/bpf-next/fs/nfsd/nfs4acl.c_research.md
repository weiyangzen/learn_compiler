# Research: sources/bpf-next/fs/nfsd/nfs4acl.c

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/nfs4acl.c`
- Purpose: converts between POSIX ACLs and NFSv4 ACLs, and serializes/deserializes special NFSv4 ACE “who” values.
- Important symbols: `nfsd4_get_nfs4_acl()` builds an NFSv4 ACL from inode/default POSIX ACLs; `nfs4_acl_nfsv4_to_posix()` performs the reverse via `posix_acl_state`; `nfsd4_acl_to_attr()` integrates conversion into setattr-style attribute application; helpers include `mask_from_posix()`, `low_mode_from_nfs4()`, `sort_pacl()`, `nfs4_acl_bytes()`, `nfs4_acl_get_whotype()`, and `nfs4_acl_write_who()`.
- Dependencies/configuration: depends on POSIX ACL APIs, NFSv4 ACE constants, `kuid_t/kgid_t`, and VFS attribute structures. No visible compile-time ifdefs here.
- Integration role: translation layer between NFSv4 ACL protocol semantics and local POSIX ACL storage, used during GETATTR/SETATTR-style ACL operations.
- Risks: semantics are intentionally lossy/pessimistic in places. The reverse conversion coalesces ALLOW/DENY state into POSIX mode-like permissions, which cannot represent arbitrary NFSv4 ACLs. Default/inheritable ACE handling is tricky; the code copies missing owner/group/other ACEs from the effective set to avoid nonsensical all-deny default ACLs.
- Study notes: this file is algorithmic. The two big flows are POSIX->NFSv4 (`_posix_to_nfsv4_one`) and NFSv4->POSIX (`process_one_v4_ace` plus `posix_state_to_acl`). The sort helpers exist only because `posix_acl_valid()` requires ordered USER/GROUP entries.
