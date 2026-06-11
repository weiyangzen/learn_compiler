# Research: sources/bpf-next/drivers/infiniband/hw/erdma/erdma_cm.c

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/erdma/erdma_cm.c`
This file implements ERDMA’s iWARP connection manager over TCP/MPA. Core symbols are CEP lifecycle helpers, socket upcall interception, MPA request/reply encode/decode (`erdma_send_mpareqrep()`, `erdma_recv_mpa_rr()`), workqueue-based state handling in `erdma_cm_work_handler()`, and the exported IWCM operations `erdma_connect()`, `erdma_accept()`, `erdma_reject()`, and listen management. Integration-wise it glues sockets, `iw_cm_id`, and QP state transitions together; the biggest risks are complex refcount/in-use/work reuse interactions and many teardown paths that must disassociate sockets, timers, CEP refs, and QP refs in the right order.
