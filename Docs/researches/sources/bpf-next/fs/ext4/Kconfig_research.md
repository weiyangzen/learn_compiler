# Research: sources/bpf-next/fs/ext4/Kconfig

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext4/Kconfig`
- Purpose and integration: ext4 build-time feature matrix and user-facing configuration menu.
- Important symbols/config: `EXT4_FS` selects major dependencies (`BUFFER_HEAD`, `JBD2`, `CRC16/32`, `FS_IOMAP`); `EXT4_USE_FOR_EXT2` allows ext4 to service ext2 mounts when `EXT2_FS=n`; optional features include `EXT4_FS_POSIX_ACL`, `EXT4_FS_SECURITY`, `EXT4_DEBUG`, and `EXT4_KUNIT_TESTS`.
- Risks and study notes: this file explains several integration assumptions seen later in code, especially journaling, checksums, encryption helpers, and ACL/security xattr support. `EXT4_USE_FOR_EXT2` is a notable cross-filesystem integration knob.
