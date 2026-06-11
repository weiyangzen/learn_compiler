# Research: sources/bpf-next/include/linux/fsnotify.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsnotify.h`
Purpose: inline VFS-facing fsnotify hook layer for inode/dentry/path/file/mount/superblock events and permission checks.
Key symbols/config: watcher checks, `fsnotify_name/dirent/inode/parent/path/file`, permission helpers gated by `CONFIG_FANOTIFY_ACCESS_PERMISSIONS`, and event helpers for move/create/delete/link/open/close/xattr/change/mount attach/detach.
Dependencies/integration: builds on `fsnotify_backend.h`, audit, VFS dentries/inodes/files, superblock watcher accounting, and fanotify/HSM support.
Risks/study notes: many helpers intentionally fast-path out if no watchers exist, so instrumentation may disappear unless marks are present. Permission hooks explicitly assert that sb freeze write protection must not be held for some access paths, which is a subtle lock-ordering rule worth tracking.
