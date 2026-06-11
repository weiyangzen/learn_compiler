# Research: sources/bpf-next/drivers/infiniband/core/uverbs_std_types_qp.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_qp.c`
- Purpose: QP create/destroy implementation with support for several QP types, RWQ indirection tables, SRQ/XRCD relations, async events, and capability negotiation.
- Important symbols: `uverbs_free_qp()` handles mcast cleanup rules, destroys the QP, drops XRCD refs, and releases async-event state; `check_creation_flags()` constrains allowed flag/QP-type combinations; `set_caps()` copies capability fields in either direction; `UVERBS_METHOD_QP_CREATE` validates attr combinations per QP type and calls `ib_create_qp_user`; `QP_DESTROY` returns async event counts.
- Dependencies/config: consumes PD/CQ/SRQ/RWQ_IND_TBL/XRCD/ASYNC_EVENT objects, uses raw-packet capability checks via `rdma_uattrs_has_raw_cap()`, and depends on driver destroy/create QP support through `ib_create_qp_user`.
- Integration role: one of the main object builders in the uverbs graph, connecting queues, protection domains, receive queues, and event delivery.
- Risks: attr-combination matrix is complex and type-specific; XRC target vs initiator behavior differs substantially; create flags contain a uverbs-only `SQ_SIG_ALL` bit that must be stripped before entering driver code.
- Study notes: if studying object dependency rules in this subsystem, this file is the best example of how the attr framework encodes mutually exclusive and conditional handle relationships.
