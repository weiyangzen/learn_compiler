# Research: sources/bpf-next/io_uring/opdef.h

Source group: `group-003894-71392226393d`
Grouped report: `Docs/researches/groups/group-003894-71392226393d_research.md`

## `sources/bpf-next/io_uring/opdef.h`
Defines the schema for opcode metadata consumed by the core. Important types are `struct io_issue_def` and `struct io_cold_def`, covering capability bits, async/filter sizes, prep/issue hooks, and cold-path hooks like `cleanup`, `fail`, and `sqe_copy`. Dependencies are minimal and intentional. Integration role is architectural: it formalizes how the generic core can treat all opcodes uniformly while still dispatching per-op behavior. Risks are mostly maintenance-related because bitfields here directly control core paths such as file assignment, workqueue hashing, buffer selection, and poll handling. Study notes: use this header to decode the meaning of each column in `opdef.c`.
