# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs.c

Source group: `group-002013-31c39138ddd3`
Grouped report: `Docs/researches/groups/group-002013-31c39138ddd3_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs.c`
- Purpose: common RTRS core utilities shared by client and server: information-unit allocation/posting, CQ/QP creation, heartbeat transport, address parsing/formatting, and RDMA-device/PD pooling.
- Important symbols:
  `rtrs_iu_alloc/free/post_recv/post_send/post_rdma_write_imm()`,
  `rtrs_cq_qp_create()/destroy()`,
  heartbeat helpers `rtrs_init_hb()/start_hb()/stop_hb()/send_hb_ack()`,
  address helpers `rtrs_addr_to_sockaddr()/sockaddr_to_str()/rtrs_addr_to_str()`,
  RDMA device pool helpers `rtrs_rdma_dev_pd_*`, `rtrs_ib_dev_find_or_add()/put()`.
- Dependencies:
  generic kernel memory/network helpers, RDMA verbs/CM through `rtrs-pri.h`, and logging macros.
- Integration role:
  infrastructure layer under both `rtrs-clt.c` and `rtrs-srv.c`; it centralizes recurring RDMA boilerplate and device reuse.
- Risks:
  helper correctness is ABI-critical: zero-length SGE checks, QP event forwarding via `rdma_notify()`, heartbeat scheduling, and PD pool reference counting. `rtrs_ib_dev_find_or_add()` matches devices by `node_guid`, which is an important identity assumption.
- Study notes:
  this file explains many “magic” helpers used elsewhere. The heartbeat path is minimal: send empty RDMA WRITE with IMM on connection 0 and rely on peer callbacks for recovery.
