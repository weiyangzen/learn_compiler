# Research: sources/bpf-next/fs/ocfs2/resize.h

Source group: `group-003646-fe97bd3f8834`
Grouped report: `Docs/researches/groups/group-003646-fe97bd3f8834_research.md`

## `sources/bpf-next/fs/ocfs2/resize.h`
- Purpose: Declares the two resize entrypoints.
- Important symbols: `ocfs2_group_extend()` and `ocfs2_group_add()`.
- Dependencies/configuration: Minimal header; callers must provide an inode context and, for add, a validated `struct ocfs2_new_group_input`.
- Integration role: Public resize API surface within OCFS2.
- Risks: None in the header itself; all meaningful constraints live in `resize.c`.
- Study notes: This file is only a declaration shim.
