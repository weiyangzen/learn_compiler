# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/rc.h

Source group: `group-001984-8e81be651dfb`
Grouped report: `Docs/researches/groups/group-001984-8e81be651dfb_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/rc.h`
- Purpose: small RC helper header shared by RC code paths.
- Important symbols: `OP(x)` aliases RC opcode names; `update_ack_queue()` advances both ACK queue tail pointers and resets `s_ack_state`; `rc_defered_ack()` queues a QP on `rcd->qp_wait_list`; `restart_sge()` converts PSN delta to byte offset; `release_rdma_sge_mr()` drops responder MR refs safely.
- Dependencies: `rvt_qp`, `rvt_swqe`, `rvt_ack_entry`, `rvt_restart_sge()`, `rvt_put_mr()`, queue sizing through `rvt_size_atomic()`.
- Integration role: codifies the small invariants that `rc.c` depends on for resend and deferred-ACK handling.
- Risks/study notes: helpers are simple but mutate shared queue state directly; the misspelled `rc_defered_ack` is API surface inside this driver and appears widely used.
