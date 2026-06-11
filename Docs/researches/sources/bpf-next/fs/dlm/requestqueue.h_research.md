# Research: sources/bpf-next/fs/dlm/requestqueue.h

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/requestqueue.h`
- Purpose: public API for requestqueue operations.
- Important symbols: add/process/purge declarations plus `dlm_wait_requestqueue()`.
- Dependencies: `struct dlm_ls`, `struct dlm_message`.
- Integration role: called from receive and recovery paths.
- Risks: `dlm_wait_requestqueue()` is declared but not implemented in the visible subset, so cross-file verification is needed in the full tree.
- Study notes: queueing is recovery-specific, not a general transport backlog.
