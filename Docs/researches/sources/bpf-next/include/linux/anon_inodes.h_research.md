# Research: sources/bpf-next/include/linux/anon_inodes.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/anon_inodes.h`
- Purpose: API for creating anonymous inodes/files/FDs used by kernel subsystems that expose file-descriptor interfaces without backing filesystem objects.
- Important symbols: `anon_inode_getfile()`, `_getfile_fmode()`, `_create_getfile()`, `anon_inode_getfd()`, `_create_getfd()`.
- Dependencies/integration: consumers provide `file_operations`, private data, flags, optional `context_inode`; commonly used by eventfd-like or virtual FD subsystems.
- Risks/study notes: lifetime and security semantics come from the provided `file_operations` and context inode; this header exposes creation primitives only, so misuse can create powerful internal handles without normal pathname mediation.
