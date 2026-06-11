# Research: sources/bpf-next/io_uring/fdinfo.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/fdinfo.c`
- Purpose: `/proc/.../fdinfo` renderer for io_uring rings.
- Important symbols: `io_uring_show_fdinfo()`, internal dump of SQ/CQ heads/tails, SQEs/CQEs, SQPOLL thread stats, fixed files/buffers, poll list, CQ overflow list, and optional NAPI state.
- Dependencies/integration: relies on ring shared memory layout, opcode metadata (`io_uring_get_opcode`, `io_issue_defs`), cancel table, file/buffer tables, and proc seq_file APIs.
- Risks/study notes: output can be imprecise on active rings because some fields are sampled locklessly; uses `mutex_trylock()` specifically to avoid seq-lock/uring-lock deadlock.
