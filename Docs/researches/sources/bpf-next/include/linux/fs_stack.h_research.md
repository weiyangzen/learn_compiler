# Research: sources/bpf-next/include/linux/fs_stack.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fs_stack.h`
Purpose: helpers for stackable filesystems to mirror inode attributes without requiring `i_rwsem`.
Key symbols/config: externs `fsstack_copy_attr_all()` / `fsstack_copy_inode_size()`, plus inline atime/time copy helpers.
Dependencies/integration: used by overlay/stacking-style filesystems to propagate lower inode metadata to upper inodes.
Risks/study notes: only timestamps are handled inline here; broader attribute copy semantics live out-of-line. The comment explicitly says these functions do not require `i_rwsem`, which matters for lock reasoning.
