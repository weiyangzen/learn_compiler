# Research: sources/bpf-next/security/landlock/fs.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/fs.h`
Purpose: declares Landlock inode/file/superblock security blobs and filesystem hook/rule APIs. Important symbols: `struct landlock_inode_security`, `struct landlock_file_security`, `struct landlock_superblock_security`, `landlock_file()`, `landlock_inode()`, `landlock_superblock()`, `landlock_add_fs_hooks()`, and `landlock_append_fs_rule()`. Dependencies: `access.h`, `cred.h`, `ruleset.h`, `setup.h`. Integration role: defines where `fs.c` stores per-object cached access and signal-owner state inside LSM blobs. Risks/study notes: `fown_subject` lifetime is tied to deferred ruleset puts; audit-only `fown_layer` and `deny_masks` depend on layer-count assumptions checked by static assertions.
