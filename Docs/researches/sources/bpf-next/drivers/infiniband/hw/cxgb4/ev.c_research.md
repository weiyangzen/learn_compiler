# Research: sources/bpf-next/drivers/infiniband/hw/cxgb4/ev.c

Source group: `group-001976-db04570b7809`
Grouped report: `Docs/researches/groups/group-001976-db04570b7809_research.md`

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/ev.c`
- Purpose: asynchronous event handling for CQE-based errors and CQ notifications. It converts adapter async/error CQEs into `ib_event`s for QPs and CQs.
- Important symbols/configuration: `c4iw_ev_dispatch()` for CQE error routing, `post_qp_event()` for event generation and optional QP transition to `C4IW_QP_STATE_TERMINATE`, and `c4iw_ev_handler()` for normal CQ notification by queue id.
- Dependencies: CQE field macros from `t4.h`, xarray lookups for QPs/CQs, QP refcount and CQ refcount helpers, and `c4iw_modify_qp()` for protocol-driven terminate transitions.
- Integration role: invoked from deferred FW6 message handling (`FW6_TYPE_CQE`) and from adapter notification queue processing. It is the async-error side of the completion path, complementing `cq.c` polling.
- Risks: error reporting depends on successful QP/CQ lookup from IDs embedded in the CQE. Lost or stale IDs degrade to logging only. The dispatch path also mixes event generation with protocol action, e.g. pushing RTS QPs to TERMINATE before notifying the upper layer.
- Study notes: useful map from Chelsio CQE statuses to InfiniBand events lives in the `switch (CQE_STATUS(err_cqe))`. `dump_err_cqe()` plus `print_tpte()` are valuable for diagnosing bad STAG/access failures.
