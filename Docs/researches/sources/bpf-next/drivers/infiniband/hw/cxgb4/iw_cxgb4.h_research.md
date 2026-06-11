# Research: sources/bpf-next/drivers/infiniband/hw/cxgb4/iw_cxgb4.h

Source group: `group-001976-db04570b7809`
Grouped report: `Docs/researches/groups/group-001976-db04570b7809_research.md`

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/iw_cxgb4.h`
- Purpose: central driver header defining public/internal types, state enums, inline helpers, ABI hooks, and function prototypes for the cxgb4 RDMA implementation.
- Important symbols/configuration: core objects `c4iw_dev`, `c4iw_rdev`, `c4iw_qp`, `c4iw_cq`, `c4iw_mr`, `c4iw_ep`, `c4iw_listen_ep`, `c4iw_ucontext`; CM state/flag/history enums; MPA constants and wire structs; `c4iw_wr_wait`; resource tables; queue-doorbell/mmap helpers; `c4iw_max_read_depth` and `cur_max_read_depth()`.
- Dependencies: Linux core primitives, RDMA core headers, cxgb4/cxgb4_uld/l2t/t4 hardware headers, and userspace ABI header `<rdma/cxgb4-abi.h>`.
- Integration role: defines the shared contract across CM, CQ, memory, QP, event, and device code. Many files depend on its inline helpers for refcounting, wait/wakeup, queue lookups, mmap bookkeeping, and state translation.
- Risks: macros like `c4iw_put_ep`, `c4iw_get_ep`, and wait/ref helpers assume valid object lifetime and nonzero krefs; misuse will turn into hard-to-debug teardown bugs. The header tightly couples software objects to Chelsio hardware formats, so structural changes propagate widely.
- Study notes: treat this as the schema for the subsystem. `struct c4iw_ep` explains most CM fields; `struct c4iw_qp_attributes` explains what `c4iw_modify_qp()` callers are trying to control; mmap helpers clarify userspace CQ/QP BAR exposure.
