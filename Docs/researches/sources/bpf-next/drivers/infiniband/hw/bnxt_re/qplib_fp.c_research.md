# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_fp.c

Source group: `group-001973-36d7250b46ca`
Grouped report: `Docs/researches/groups/group-001973-36d7250b46ca_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_fp.c`
- Purpose: queue-pair/completion fast path plus some object lifecycle helpers. It posts send/recv/SRQ work, services NQ interrupts and CQ polling, fabricates flush completions, and implements QP/CQ/SRQ create/query/modify/destroy commands against firmware.
- Important symbols/configuration: `bnxt_qplib_post_send()` and `bnxt_qplib_post_recv()` build hardware WQEs; `bnxt_qplib_poll_cq()` decodes CQEs into `bnxt_qplib_cqe`; `bnxt_qplib_service_nq()` drains notification queues; `bnxt_qplib_add_flush_qp()` and `bnxt_qplib_process_flush_list()` manage error flushing; `bnxt_qplib_create_qp*()`, `bnxt_qplib_modify_qp()`, and `bnxt_qplib_create_cq()/create_srq()` bridge fast-path objects to the RCFW command path.
- Dependencies: relies on firmware ABI structs from `roce_hsi.h`, queue primitives from `qplib_res.h`, command transport from `qplib_rcfw.h`, and wrapper types from `bnxt_re.h` for user CQ/SRQ toggle pages and RDMA-facing callbacks.
- Integration role: this is the data-path engine used by the RDMA verbs implementations registered in `main.c`. It converts software work requests into BAR doorbells and ring entries, and converts device completions/async queue events back into CQ callbacks, SRQ events, and flush/error state.
- Risks: queue bookkeeping is intricate: `swq_start/swq_last`, producer/consumer indices, variable-size WQEs, and PSN/MSN side tables must stay in lockstep with hardware. Error handling is split between CQE errors, async QP errors, and terminal CQEs. The WA9060 phantom-completion workaround introduces extra state (`condition`, `single`, `send_phantom`) that is easy to misread. IRQ/tasklet/workqueue interactions around NQ shutdown are also delicate.
- Study notes: read in this order: NQ service, WQE posting, CQ polling, then flush/error paths. The send path is easiest to understand by type family: send/UD, RDMA, atomic, FRMR, bind, and QP1 raw/GSI. Watch how `dbinfo.max_slot`, `wqe_mode`, and PSN helpers in the header change queue accounting.
