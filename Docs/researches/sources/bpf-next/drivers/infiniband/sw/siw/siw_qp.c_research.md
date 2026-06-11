# Research: sources/bpf-next/drivers/infiniband/sw/siw/siw_qp.c

Source group: `group-002010-9cd0e45cd8ea`
Grouped report: `Docs/researches/groups/group-002010-9cd0e45cd8ea_research.md`

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_qp.c`
- Purpose: common QP logic shared by TX/RX: protocol opcode table, socket callbacks after QP takeover, QP state transitions, TERMINATE construction, queue flushing, ORQ/IRQ handling, CQ completion enqueue, and QP xarray lifecycle.
- Important symbols/configuration: `iwarp_pktinfo[]` binds each RDMAP opcode to header templates and RX handlers; `siw_qp_modify()` is the core state machine; `siw_send_terminate()` builds best-effort TERM packets; `siw_sqe_complete()`/`siw_rqe_complete()` publish CQEs.
- Dependencies/integration: bridges CM-controlled sockets to QP RX/TX processing; used by verbs state changes, RX error handling, and TX completion paths.
- Risks: state transitions have side effects outside the QP object (`siw_qp_cm_drop()`), so lock ordering matters. `siw_send_terminate()` reconstructs protocol context from current TX/RX state and can be wrong if state is already partially torn down.
- Study notes: read alongside `siw.h`; this is where abstract states become concrete transitions and completions.
