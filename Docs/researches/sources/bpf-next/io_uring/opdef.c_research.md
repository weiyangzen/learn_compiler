# Research: sources/bpf-next/io_uring/opdef.c

Source group: `group-003894-71392226393d`
Grouped report: `Docs/researches/groups/group-003894-71392226393d_research.md`

## `sources/bpf-next/io_uring/opdef.c`
Central opcode definition table for io_uring. Important data are `io_issue_defs[]` (capabilities, async size, prep/issue function pointers, BPF filter metadata) and `io_cold_defs[]` (opcode names, cleanup/fail/sqe_copy hooks), plus validators `io_uring_op_supported()` and `io_uring_optable_init()`. It depends on nearly every opcode implementation module and is the bridge between numeric UAPI opcodes and internal behavior. Integration role is crucial: `io_uring.c` consults these tables for validation, file needs, polling/offload decisions, BPF filtering, cleanup, and issue dispatch. Risks are table drift and flag inconsistencies; a wrong bit here changes generic core behavior for an opcode without touching that opcode’s source. Study notes: when researching any opcode, start here to learn whether it needs files, supports buffer selection or iopoll, allocates async state, or has special cleanup/failure hooks.
