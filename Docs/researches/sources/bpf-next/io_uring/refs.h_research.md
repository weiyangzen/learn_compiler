# Research: sources/bpf-next/io_uring/refs.h

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/refs.h`
- Purpose: request refcount helpers for `struct io_kiocb`.
- Important symbols: `REQ_F_REFCOUNT` contract, overflow guard macro `req_ref_zero_or_close_to_overflow`, `req_ref_inc_not_zero()`, `req_ref_put_and_test*()`, `io_req_set_refcount()`.
- Dependencies/integration: used by timeout and other long-lived async paths that need explicit request lifetime management.
- Risks/study notes: warnings enforce that refcount helpers are only used when `REQ_F_REFCOUNT` is set; the overflow check mirrors MM-style defensive ref handling.
