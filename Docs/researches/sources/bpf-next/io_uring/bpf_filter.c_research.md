# Research: sources/bpf-next/io_uring/bpf_filter.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/bpf_filter.c`
- Purpose: classic-BPF-based SQE filtering for io_uring restrictions.
- Important symbols: `struct io_bpf_filter`, sentinel `dummy_filter`, `__io_uring_run_bpf_filters()`, filter-set refcount/COW management, `io_uring_check_cbpf_filter()` validator, and `io_register_bpf_filter()`.
- Dependencies/integration: uses RCU, refcounting, socket-BPF program creation, opcode metadata (`io_issue_defs`), and `io_restriction` ownership semantics.
- Risks/study notes: filter chains are append-front; deny-all for unspecified opcodes is encoded by installing `dummy_filter`. The filter validator rewrites `BPF_ABS`/`BPF_LEN` loads into context-safe forms and rejects unsupported instructions.
