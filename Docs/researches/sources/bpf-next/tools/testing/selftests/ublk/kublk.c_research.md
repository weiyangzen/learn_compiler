# Research: sources/bpf-next/tools/testing/selftests/ublk/kublk.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/kublk.c`
Purpose: main userspace ublk control daemon and CLI, covering device lifecycle, io_uring-based queue servicing, target dispatch, recovery, quiesce, size updates, feature listing, and shared-memory registration. Important symbols: target registry `tgt_ops_list`, control command wrappers `ublk_ctrl_*`, queue/thread init paths, I/O engine helpers (`ublk_queue_io_cmd`, `ublk_handle_cqe`, `ublk_process_io`), daemon startup in `ublk_start_daemon()`, SCM_RIGHTS-based shared-memory listener, and CLI command handlers in `main()`. Dependencies/integration: central integration point for all ublk target modules and tests; it depends on `/dev/ublk-control`, `/dev/ublkcN`, liburing, pthreads, eventfd/shared-memory IPC, and many UAPI flags. Risks/study notes: this file carries most ABI-sensitive logic, especially `user_data` bit packing, per-thread queue mapping, and startup/shutdown ordering; shared-memory registration has two code paths (`sock` and hugepage file) that must stay coherent.
