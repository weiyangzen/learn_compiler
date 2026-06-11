# Research: sources/bpf-next/drivers/infiniband/core/verbs.c

Source group: `group-001971-a737a52e5ce0`
Grouped report: `Docs/researches/groups/group-001971-a737a52e5ce0_research.md`

## `sources/bpf-next/drivers/infiniband/core/verbs.c`
Purpose: RDMA core verbs glue layer. It exports generic helpers and lifecycle wrappers for PDs, AHs, SRQs, QPs, CQs, MRs, WQs, multicast, XRC domains, port/speed conversion, and drain/query/modify helpers that drivers plug into through `ib_device->ops`.

Important symbols/configuration: string tables `ib_events[]` and `wc_statuses[]`; rate conversion helpers `ib_rate_to_mult`, `mult_to_ib_rate`, `ib_rate_to_mbps`; link/speed helpers `ib_port_attr_to_speed_info`, `rdma_port_get_link_layer`, `ib_get_eth_speed`; resource constructors/destructors like `__ib_alloc_pd`, `rdma_create_ah`, `ib_create_qp_user`, `__ib_create_cq`, `ib_alloc_mr`; QP transition policy table `qp_state_table` checked by `ib_modify_qp_is_ok`; drain helpers `ib_drain_sq/rq/qp`.

Dependencies: heavy use of `rdma/ib_verbs.h`, `ib_cache.h`, `ib_addr.h`, `ib_umem.h`, `rw.h`, `lag.h`, Linux net/IP helpers, security hooks, restrack, and provider callbacks in `device->ops`. Many functions depend on GID reference helpers (`rdma_hold_gid_attr`, `rdma_put_gid_attr`) and LAG/MAC resolution paths.

Integration role: this is the contract boundary between RDMA core and HW drivers. It normalizes object allocation, reference counting, SGID handling, protocol checks, RoCE MAC resolution, security hooks, restrack bookkeeping, and common fallback behavior when drivers do not implement optional ops.

Risks: dense ownership rules around `sgid_attr` and internal refs make leaks/use-after-put easy if callers skip `rdma_destroy_ah_attr` or misuse fill/unfill helpers; many wrappers optimistically update cached state after provider ops and rely on provider correctness; QP modify path mixes protocol validation, automatic counter binding, LAG slave lookup, and security hooks, so subtle ordering bugs would be hard to isolate; destroy paths often require zero `usecnt`, making refcount imbalance a common failure mode.

Study notes: follow object patterns by pairings such as alloc/dealloc and create/destroy; trace `rdma_fill_sgid_attr`/`rdma_unfill_sgid_attr`/`rdma_update_sgid_attr` first, then `_ib_modify_qp`; `qp_state_table` is the core policy matrix for legal state transitions; for RoCE behavior, focus on `ib_init_ah_attr_from_wc`, `ib_resolve_eth_dmac`, and header/GID parsing helpers.
