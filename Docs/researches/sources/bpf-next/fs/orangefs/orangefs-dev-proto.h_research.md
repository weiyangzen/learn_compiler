# Research: sources/bpf-next/fs/orangefs/orangefs-dev-proto.h

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/orangefs-dev-proto.h`
- Purpose: shared protocol constants for OrangeFS kernel/userspace device communication.
- Important symbols/config: `ORANGEFS_VFS_OP_*` op codes, `ORANGEFS_FEATURE_READAHEAD`, `ORANGEFS_MAX_DEBUG_STRING_LEN`, `ORANGEFS_MAX_DIRENT_COUNT_READDIR`, and inclusion of `upcall.h`/`downcall.h`.
- Dependencies: consumed everywhere protocol framing or op typing matters.
- Integration role: central ABI identifier set used by `/dev/pvfs2-req`, op allocators, and service logic.
- Risks: op codes and struct layouts must stay synchronized with userspace daemon; comments emphasize multiples-of-8 sizing for 32/64-bit cleanliness.
- Study notes: `READDIRPLUS` and `FEATURES` codes exist even though their handlers are not shown in this subset.
