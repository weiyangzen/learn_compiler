# Research: sources/bpf-next/fs/ceph/xattr.c

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/ceph/xattr.c`
Purpose: CephFS xattr implementation, including synthetic `ceph.*` virtual xattrs, cached real xattr decoding/encoding, and MDS-backed set/get/list operations.
Key symbols: virtual xattr tables (`ceph_dir_vxattrs`, `ceph_file_vxattrs`, `ceph_common_vxattrs`), cached xattr RB-tree helpers (`__set_xattr`, `__get_xattr`, `__build_xattrs`, `__ceph_build_xattrs_blob`), public ops (`__ceph_getxattr`, `ceph_listxattr`, `__ceph_setxattr`), and security/ACL context helpers.
Dependencies/integration: uses caps and getattr from Ceph inode state, MDS requests for synchronous fallback, quota/snaprealm state for some `ceph.*` attributes, fscrypt/security hooks, and the exported `ceph_xattr_handlers`.
Risks/study notes: dual fast path vs sync path is important: local mutation only happens with exclusive xattr caps and bounded blob size, otherwise it round-trips to MDS. Lock-dropping/retry in `__build_xattrs` and `__ceph_setxattr` is subtle, and security-label access during trace fill explicitly guards against deadlock with `-EBUSY`.
