# Research: sources/bpf-next/io_uring/sqpoll.h

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/sqpoll.h`
- Purpose: SQPOLL shared-state definition and API declarations.
- Important symbols: `struct io_sq_data`, `sqpoll_task_locked()`, creation/stop/park/unpark/affinity helpers.
- Dependencies/integration: used by register, ring setup/teardown, and SQPOLL runtime code.
- Risks/study notes: `sqpoll_task_locked()` requires `sqd->lock`; many callers rely on that lock/RCU pairing for safe thread pointer access.
