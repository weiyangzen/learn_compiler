# Research: sources/bpf-next/fs/ext4/acl.h

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext4/acl.h`
- Purpose and integration: ext4 ACL wire-format header plus public ACL API declarations.
- Important symbols/config: defines `EXT4_ACL_VERSION`, packed entry/header types, and the sizing helpers `ext4_acl_size()` / `ext4_acl_count()`. Under `CONFIG_EXT4_FS_POSIX_ACL` it exports real hooks; otherwise it provides stubs/`NULL` hooks.
- Risks and study notes: the size/count helpers encode the mixed short/full-entry layout rule and are essential for parsing correctness. This header is the ABI reference for ext4 ACL xattr payloads.
