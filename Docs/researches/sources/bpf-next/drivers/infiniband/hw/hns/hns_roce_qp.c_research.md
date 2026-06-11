# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_qp.c

Source group: `group-001989-6ace521efa5e`
Grouped report: `Docs/researches/groups/group-001989-6ace521efa5e_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_qp.c`
- Purpose: HNS queue-pair creation, sizing, lookup, lifecycle, event handling, flushing, and QP table/bank management.
- Important symbols/configuration: `alloc_qpn()` uses bank-based allocation with affinity/load balancing; `set_qp_param()` derives SQ/RQ geometry from user/kernel inputs and capability flags; `alloc_qp_buf()` packs SQ/ext-SGE/RQ regions into an `hns_roce_mtr`; `alloc_qp_db()` sets up direct-WQE mmap and DB record mappings; `hns_roce_create_qp_common()` is the main constructor; `hns_roce_modify_qp()` serializes state transitions under `hr_qp->mutex`.
- Dependencies: depends on CQ objects, PD/XRCD/ucontext state, MTR helpers, DB mapping helpers, RDMA udata validation helpers, xarray/IDA infrastructure, and HW `modify_qp`/flow-control hooks.
- Integration role: central execution-path object management. It connects userspace ABI requests to QPC/IRRL/TRRL/SCCC allocations and also ties QPs into CQ-linked lists for software-assisted flush/error handling.
- Risks: high concurrency surface area: xarray refs, CQ locks, QP mutex, flush work, and device error traversal all interact; bank-based QPN encoding hides low bits as bank selectors; HIP08/HIP09 and inline/ext-SGE feature differences materially change queue sizing and flush support.
- Study notes: study in layers: QPN banking, queue geometry calculation, buffer/doorbell allocation, then create/store/remove/destroy. The flush path (`flush_cqe`, async work, refcount completion) is worth tracing separately because it is not just ordinary teardown.
