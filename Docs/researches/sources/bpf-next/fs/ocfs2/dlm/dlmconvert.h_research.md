# Research: sources/bpf-next/fs/ocfs2/dlm/dlmconvert.h

Source group: `group-003641-b2288311bf4f`
Grouped report: `Docs/researches/groups/group-003641-b2288311bf4f_research.md`

## `sources/bpf-next/fs/ocfs2/dlm/dlmconvert.h`
- Purpose: exports the two public conversion entrypoints.
- Important symbols:
  - `dlmconvert_master(...)`
  - `dlmconvert_remote(...)`
- Dependencies/configuration: only forward-declares use of `struct dlm_ctxt`, `struct dlm_lock_resource`, `struct dlm_lock`, and `enum dlm_status` via included headers at call sites.
- Integration role: lets `dlmlock.c` dispatch convert requests based on whether the local node is current master.
- Risks: minimal; interface stability matters because the convert path threads AST and recovery side effects through these calls.
- Study notes: header is intentionally narrow; nearly all convert behavior is private to `dlmconvert.c`.
