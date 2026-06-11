# Research: sources/bpf-next/io_uring/advise.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/advise.c`
- Purpose: io_uring handlers for `madvise` and `fadvise`.
- Important symbols: prep/issue pairs `io_madvise_prep()/io_madvise()` and `io_fadvise_prep()/io_fadvise()`, request-private structs `io_madvise` and `io_fadvise`, and `io_fadvise_force_async()` policy.
- Dependencies/integration: decodes fields from `io_uring_sqe`, uses `do_madvise()` or `vfs_fadvise()`, sets `REQ_F_FORCE_ASYNC` where blocking behavior is possible, and returns `IOU_COMPLETE`.
- Risks/study notes: multiple SQE fields are repurposed (`off`, `addr`, `len`, `fadvise_advice`); config gates return `-EOPNOTSUPP` when syscalls/MMU support is absent.
