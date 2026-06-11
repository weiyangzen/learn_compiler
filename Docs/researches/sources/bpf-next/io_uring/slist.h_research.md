# Research: sources/bpf-next/io_uring/slist.h

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/slist.h`
- Purpose: internal singly-linked list helpers for work lists used in io-wq/task-work style queues.
- Important symbols: iteration macros, `wq_list_add_tail`, `wq_list_cut`, `wq_stack_add_head`, `wq_stack_extract`, `wq_next_work`.
- Dependencies/integration: depends on `io_wq_work_node` / `io_wq_work_list` / `io_wq_work` definitions from `io_uring_types.h`.
- Risks/study notes: simple container logic, but ordering uses `WRITE_ONCE` only on list head publication; callers are responsible for higher-level synchronization.
