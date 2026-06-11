# Research: sources/bpf-next/drivers/infiniband/hw/irdma/utils.c

Source group: `group-001994-20cb045b776d`
Grouped report: `Docs/researches/groups/group-001994-20cb045b776d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/utils.c`
- Purpose: shared runtime utility layer for `irdma`: ARP/cache management, netdev/IP notifier handling, CQP request lifecycle, QP/CQ refcounting, terminate/flush handling, PUDA/IEQ packet helpers, HW stats polling, PBLE/page mapping helpers, and small register access wrappers.
- Important symbols:
  - ARP/IP: `irdma_arp_table()`, `irdma_add_arp()`, `irdma_add_ip()`, IPv4/IPv6 notifier callbacks, `irdma_gid_change_event()`.
  - CQP lifecycle: `irdma_alloc_and_get_cqp_request()`, `irdma_put_cqp_request()`, `irdma_handle_cqp_op()`, `irdma_wait_event()`, pending cleanup helpers, `irdma_cqp_cmd_names`, `irdma_cqp_crit_err()`.
  - Object lifetime: `irdma_qp_add_ref()/rem_ref()`, `irdma_cq_add_ref()/rem_ref()`, `irdma_get_qp()`.
  - QP/CQ ops: `irdma_cqp_*_cmd()` wrappers, `irdma_hw_modify_qp()`, terminate timer helpers, CQ/SRQ destroy helpers.
  - PUDA/IEQ: `irdma_ieq_get_qp()`, `irdma_puda_ieq_get_ah_info()`, `irdma_puda_get_tcpip_info()`, `irdma_ieq_update_tcpip_info()`.
  - Stats/PBLE: `irdma_cqp_gather_stats_cmd()`, `irdma_prm_get_pbles()/return_pbles()`, paged PBLE memory alloc/free, DMA mapping helpers.
  - Flush completions: `irdma_generate_flush_completions()`, `irdma_generated_cmpls()`.
- Dependencies/integration:
  - Tied directly to Linux RDMA core (`ib_device`, events, CQ/QP objects), network stack notifiers (`NETDEV_*`, neighbor events), DMA APIs, timers/workqueues, and lower-level `irdma_sc_*` / UK / CQP helpers from the rest of the driver.
  - Serves as the common backend used by verbs, CM, PUDA, and teardown/reset paths.
- Risks:
  - Heavy lock/refcount interplay around QP/CQ tables, CQP request reuse, and async completion callbacks; teardown/reset races are a major study area.
  - `irdma_get_qp()` dereferences `rf->qp_table[qpn]` without a visible NULL check.
  - `irdma_ah_cqp_op()` returns `-ENOMEM` for any nonzero `status`, which discards the real failure code.
  - `irdma_generate_flush_completions()` computes SQ opcode via `FIELD_GET(IRDMAQPSQ_OPCODE, IRDMAQPSQ_OPCODE)` rather than using `wqe_qword`; that looks suspicious and worth tracing.
- Study notes:
  - Read CQP request ownership carefully: `irdma_handle_cqp_op()` increments a ref, wait-mode callers must still `irdma_put_cqp_request()` afterward.
  - Gen-specific branches matter in multiple places: deferred CQP cleanup, stats gathering, IEQ/TCP header layout parsing, and push-page support.
  - ARP cache state is mirrored both in software (`rf->arp_table`) and hardware via `irdma_manage_arp_cache()`.
