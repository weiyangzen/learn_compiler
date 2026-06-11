# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_qp.c

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_qp.c`
- Purpose: QP creation, initialization, attribute validation/modification, reset/error handling, timers, and final teardown.
- Important symbols: `rxe_qp_chk_init()`/`rxe_qp_chk_attr()` validate verbs-visible constraints; `rxe_qp_from_init()` wires PD/CQs/SRQ, socket, SQ/RQ, and tasks; `rxe_qp_from_attr()` implements state transitions and runtime reconfiguration; `rxe_qp_reset()` and `rxe_qp_error()` coordinate task draining; `rxe_qp_cleanup()` performs deferred teardown in process context.
- Dependencies/config: Uses queue code, task code, timers, address-vector helpers, and send-socket setup. Lockdep socket reclassification is behind `CONFIG_DEBUG_LOCK_ALLOC`.
- Integration role: This is the control-plane owner for QPs; requester/responder code assumes the fields and task/timer/socket setup done here.
- Risks/study notes: State transitions mix spinlock-protected fields with asynchronous workqueue/timer behavior. RC-only resources (`dst_cookie`, retrans/rnr timers, RD atomic resource array) need careful setup and cleanup symmetry.
