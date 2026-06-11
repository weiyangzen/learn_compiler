# Research: sources/bpf-next/include/rdma/rw.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/rdma/rw.h`
- Purpose: declares the generic RDMA READ/WRITE helper context used to map scatterlists/bvecs into work-request chains, optionally using MR registration or DMA IOVA mapping.
- Important symbols: `struct rdma_rw_ctx` is a tagged union with four execution modes: `single`, `map`, `iova`, and dynamically allocated `reg`; `nr_ops` counts data WRs; `type` selects the active union arm.
- Dependencies/integration: depends on verbs, CM, DMA mapping, SG/bvec APIs, and MR pools; exported helpers initialize, destroy, chain, and post WRs, and size QPs/MR pools via `rdma_rw_max_send_wr()`, `rdma_rw_init_qp()`, and `rdma_rw_init_mrs()`.
- Risks: callers must pair the correct init/destroy variant and preserve the original SG/bvec inputs for teardown; union mode mistakes would corrupt cleanup logic or WR emission.
- Study notes: inspect implementations of `rdma_rw_ctx_init*`, `rdma_rw_ctx_wrs()`, and `rdma_rw_ctx_post()` to see when the subsystem chooses direct SGEs versus temporary MR registration.
