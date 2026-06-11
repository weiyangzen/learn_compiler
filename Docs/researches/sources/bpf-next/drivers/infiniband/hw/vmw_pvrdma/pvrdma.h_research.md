# Research: sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma.h

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma.h`
Purpose: central private header for the PVRDMA driver. It defines core device/object structs, inline MMIO helpers, ring/page-dir helpers, and many enum-conversion shims between Linux RDMA types and VMware wire/ABI types.

Important symbols: `struct pvrdma_dev`, `pvrdma_cq`, `pvrdma_qp`, `pvrdma_srq`, `pvrdma_user_mr`, `pvrdma_ucontext`, `pvrdma_page_dir`, plus `to_vdev()`/`to_vcq()`/`to_vqp()` accessors. Inline helpers include register and UAR writes, page-directory pointer calculation, bitmasking via `PVRDMA_MASK()`, and verb enum translations such as `ib_wr_opcode_to_pvrdma()` and `pvrdma_wc_opcode_to_ib()`.

Dependencies/integration: includes RDMA core headers, the userspace ABI header `vmw_pvrdma-abi.h`, and internal headers `pvrdma_ring.h`, `pvrdma_dev_api.h`, and `pvrdma_verbs.h`. Nearly every `.c` file includes this header, so it is the main internal contract.

Risks/study notes: many enum conversions are raw casts, so compatibility assumes Linux and VMware enum numbering stay aligned. Fallback mappings often default to a valid-looking value rather than failing, which can hide backend/API drift.
