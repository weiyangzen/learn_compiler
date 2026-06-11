# Research: sources/bpf-next/fs/ext2/acl.h

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/ext2/acl.h`
- Defines ext2 ACL on-disk structures and compile-time ACL interface surface.
- Important symbols: `ext2_acl_entry`, `ext2_acl_entry_short`, `ext2_acl_header`, `ext2_acl_size()`, `ext2_acl_count()`, `EXT2_ACL_VERSION`.
- Integration role: shared ABI contract between ACL serialization code and ext2 xattr storage; also provides stubbed interfaces when `CONFIG_EXT2_FS_POSIX_ACL` is disabled.
- Risk/study note: size/count helpers encode the mixed short/full-entry layout assumption; any parser/serializer bug here corrupts xattr-backed ACL data.
