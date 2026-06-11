# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/iou-zcrx.c

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/iou-zcrx.c`
Purpose: C selftest binary for io_uring zero-copy receive interface queues. Important symbols are the local ABI mirror `struct t_io_uring_zcrx_ifq_reg`, zero-copy setup in `setup_zcrx()`, multishot/oneshot receive submission (`add_recvzc*`), CQE processing (`process_accept`, `process_recvzc`), server/client modes, hugepage-backed area allocation when large receive buffers are requested, and strict payload verification over a TCP stream. Dependencies are low-level and ABI-sensitive (`liburing`, `io_uring_register_ifq`, packet queue IDs, huge pages, interface index resolution); risk/study note: the copied registration struct can drift from the kernel/liburing definition, and the program uses custom skip code `42` rather than normal kselftest shell skip conventions.
