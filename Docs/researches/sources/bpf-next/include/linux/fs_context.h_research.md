# Research: sources/bpf-next/include/linux/fs_context.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fs_context.h`
Purpose: mount/reconfigure context API for the modern filesystem mount path.
Key symbols/config: `enum fs_context_purpose`, `enum fs_context_phase`, `enum fs_value_type`, `struct fs_parameter`, `struct fs_context`, `struct fs_context_operations`, tree acquisition helpers (`get_tree_*`), parse helpers, and `fc_log`/`infof`/`warnf`/`errorf` logging macros.
Dependencies/integration: VFS mount code, filesystems implementing `parse_param/get_tree/reconfigure`, LSM via `security`, and userspace `fsopen/fspick/fsmount` flows.
Risks/study notes: `phase` and `purpose` encode a state machine; filesystems must respect ownership of `fs_private`, `need_free`, and superblock flag masks. Logging is buffered/shared, so callers should use the provided macros rather than ad hoc error strings.
