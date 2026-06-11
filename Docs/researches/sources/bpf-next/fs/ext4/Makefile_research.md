# Research: sources/bpf-next/fs/ext4/Makefile

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext4/Makefile`
- Purpose and integration: object composition for the ext4 filesystem and test targets.
- Important symbols/config: `ext4-y` lists the core object set; ACL/security/encryption/verity pieces are added conditionally with `CONFIG_EXT4_FS_POSIX_ACL`, `CONFIG_EXT4_FS_SECURITY`, `CONFIG_FS_ENCRYPTION`, and `CONFIG_FS_VERITY`; KUnit objects are split into `ext4-test-objs` and `ext4-test.o`.
- Risks and study notes: this is the quickest map of ext4 subsystem boundaries. It also shows that many behaviors in the source set are optional and linked only under matching Kconfig selections.
