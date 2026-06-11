# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/iowait.c

Source group: `group-001981-12cddfab4ddf`
Grouped report: `Docs/researches/groups/group-001981-12cddfab4ddf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/iowait.c`
- Purpose: implementation of the generic I/O wait helper used by queued transmit paths to track pending work, wait flags, work items, and starvation-based priority.
- Important symbols/configuration: `iowait_init()`, `iowait_cancel_work()`, `iowait_set_work_flag()`, `iowait_priority_update_top()`, `IOWAIT_PRIORITY_STARVE_SHIFT`.
- Dependencies: `struct iowait` and related helpers from `iowait.h`, SDMA engine/request types, Linux workqueues/waitqueues, and tracing hooks in `trace_iowait.h`.
- Integration role: initializes per-owner state for two send-engine legs (`IB` and `TID`), wires restart work functions, and provides common flag/priority operations used by upper-layer queueing code such as IPOIB or verbs/TID send paths.
- Risks: priority computation compresses `priority` and starvation count into an 8-bit comparison value, so overflow/relative-weight assumptions matter; cancellation assumes TID work may be absent and checks function pointer; flag bits are simple bit positions and must match callers exactly.
- Study notes: read this as the implementation half of `iowait.h`. The two-SE model is the main concept: one logical waiter can own independent work queues for normal IB send and TID RDMA send.
