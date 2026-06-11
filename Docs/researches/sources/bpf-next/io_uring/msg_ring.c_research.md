# Research: sources/bpf-next/io_uring/msg_ring.c

Source group: `group-003894-71392226393d`
Grouped report: `Docs/researches/groups/group-003894-71392226393d_research.md`

## `sources/bpf-next/io_uring/msg_ring.c`
Implements `IORING_OP_MSG_RING` and synchronous message-ring delivery between io_uring instances, including data CQEs and fixed-FD transfer. Important symbols are `struct io_msg`, prep/issue entrypoints (`io_msg_ring_prep`, `io_msg_ring`, `io_uring_sync_msg_ring`), remote completion helpers (`io_msg_remote_post`, `io_msg_tw_complete`), and FD-send flow (`io_msg_grab_file`, `io_msg_install_complete`, `io_msg_fd_remote`). It depends on core ring file detection (`io_is_uring_fops`), fixed-file table APIs, task_work, request cache allocation, and external-context locking rules. Integration role is cross-ring signaling and resource transfer, which is especially relevant for notification-style coordination and registered-ring support. Risks include deadlock avoidance between source/target `uring_lock`s, target-ring disabled-state checks, notification loss when CQ overflow occurs after FD install, and remote task context assumptions when `IO_RING_F_TASK_COMPLETE` is set. Study notes: separate the two commands mentally: `IORING_MSG_DATA` posts CQEs; `IORING_MSG_SEND_FD` mutates the target file table.
