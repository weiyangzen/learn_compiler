# Research: sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_srq.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_srq.c`
Purpose: shared receive queue support for userspace clients.

Important symbols: `pvrdma_create_srq()`, `pvrdma_query_srq()`, `pvrdma_modify_srq()`, `pvrdma_destroy_srq()`, and `pvrdma_free_srq()`. Creation pins a user buffer, builds a page directory, sends a backend create command, and records the SRQ in `dev->srq_tbl`.

Dependencies/integration: gated by `max_srq` capability and by `pvrdma_main.c` conditionally adding SRQ ops. QPs can reference these SRQs during creation.

Risks/study notes: kernel SRQs are explicitly unsupported. Like CQ/QP code, destruction uses refcount/completion handoff to race with event delivery. Table clearing uses direct `srq_handle` indexing rather than modulo, matching the CQ/QP inconsistency.
