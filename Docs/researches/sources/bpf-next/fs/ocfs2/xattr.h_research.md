# Research: sources/bpf-next/fs/ocfs2/xattr.h

Source group: `group-003648-9f5d130383d8`
Grouped report: `Docs/researches/groups/group-003648-9f5d130383d8_research.md`

## `sources/bpf-next/fs/ocfs2/xattr.h`
- Purpose: public OCFS2 xattr interface and small shared definitions.
- Important symbols: `enum ocfs2_xattr_type` defines OCFS2 namespace indexes; `struct ocfs2_security_xattr_info` carries deferred security-xattr initialization data; `struct ocfs2_xattr_value_buf` wraps the buffer/access-function/value-root triple for external value trees.
- Exported API: list/get/set/remove xattrs, init security xattrs during inode creation, estimate required metadata/credits, attach refcount trees, reflink xattrs, and initialize security/ACLs on cloned inodes.
- Dependencies: requires Linux xattr types plus OCFS2 journaling/allocation/refcount types from other headers included transitively by users.
- Integration role: this header is the contract between `xattr.c` and the rest of OCFS2 inode/create/reflink code.
- Study notes: the most important type here is `ocfs2_xattr_value_buf`; it explains why value-tree helpers in `xattr.c` can operate across inode/block/bucket containers.
