# Research: sources/bpf-next/drivers/infiniband/hw/irdma/user.h

Source group: `group-001993-8f6667264717`
Grouped report: `Docs/researches/groups/group-001993-8f6667264717_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/user.h`
- Purpose: defines the shared user/kernel low-level RDMA queue ABI: operation codes, limits, completion status, queue structs, post descriptors, and helper prototypes.
- Important symbols/configuration:
  - Operation constants like `IRDMA_OP_TYPE_SEND`, `IRDMA_OP_TYPE_RDMA_WRITE`, `IRDMA_OP_TYPE_INV_STAG`.
  - Hardware capacity constants in `enum irdma_device_caps_const`.
  - Core queue-facing structs: `irdma_ring`, `irdma_post_sq_info`, `irdma_post_rq_info`, `irdma_qp_uk`, `irdma_cq_uk`, `irdma_srq_uk`, and their init structs.
  - Error mapping helper: `irdma_ae_to_qp_err_code`.
- Dependencies:
  - Used by `uk.c`, `type.h`, and any code that prepares or consumes shared queue state.
- Integration role:
  - Defines the software ABI for posting WQEs and polling CQEs across the driver stack.
  - Supplies the completion/error vocabulary consumed by `uk.c` and higher layers.
- Risks:
  - Many limits and enum values are hardware-facing ABI; changing them is high-risk.
  - `irdma_post_sq_info` is a dense union-based API surface; the caller must set fields consistently with `op_type`.
- Study notes:
  - For queue behavior, pair this header with `uk.c`.
  - `irdma_qp_uk` and `irdma_cq_uk` are the minimum structs needed to understand most send/receive/completion flows.
