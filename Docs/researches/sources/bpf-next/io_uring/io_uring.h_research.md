# Research: sources/bpf-next/io_uring/io_uring.h

Source group: `group-003894-71392226393d`
Grouped report: `Docs/researches/groups/group-003894-71392226393d_research.md`

## `sources/bpf-next/io_uring/io_uring.h`
Primary internal header for io_uring core helpers, feature/setup/enter flag sets, submission/completion utilities, and key inline invariants. Important configuration macros are `IORING_FEAT_FLAGS`, `IORING_SETUP_FLAGS`, `IORING_ENTER_FLAGS`, `SQE_VALID_FLAGS`, and max ring sizes; important helpers include CQE allocation/fill (`io_get_cqe*`, `io_fill_cqe_req`), deferred completion (`io_req_complete_defer`, `io_submit_flush_completions`), ring accounting (`__io_sqring_entries`, `io_commit_cqring`), and request/cache helpers. It depends on internal type definitions from `linux/io_uring_types.h`, tracepoints, `opdef.h`, `io-wq.h`, and task-work/list helpers. Integration role is to encode the rules every opcode/backend uses, especially CQ locking expectations (`io_lockdep_assert_cq_locked`) and how completions become visible to userspace. Risks are mostly semantic drift: many inline helpers assume caller-held locks or specific ring modes, so misuse can silently corrupt CQ/SQ state. Study notes: treat this as the map of “what must hold true” around completions, request refs, and ring-visible state.
