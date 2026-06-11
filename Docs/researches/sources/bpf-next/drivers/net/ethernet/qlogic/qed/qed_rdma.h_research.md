# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_rdma.h

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_rdma.h`
- Purpose: defines RDMA-wide constants, bitmap structures, runtime RDMA state, QP state, and helper prototypes/stubs.
- Important symbols: limits such as `QED_RDMA_MAX_WQE`, `QED_RDMA_MAX_MR_SIZE`, `QED_RDMA_MAX_CQE_*`; `struct qed_bmap`; `struct qed_rdma_info`; `struct qed_rdma_qp`; helper `qed_rdma_is_xrc_qp()`.
- Dependencies: includes public QED/RDMA interfaces plus private iWARP/RoCE headers.
- Integration role: shared private header for `qed_rdma.c` and protocol-specific submodules; it is the common in-memory schema for QPs, resource maps, and device state.
- Risks: `struct qed_rdma_info` contains several bitmap members (`qp_map`, `tcp_cid_map`) that are not populated in the visible implementation, so understanding “unused vs. used elsewhere” requires adjacent files. Bitfield-style `u8 active:1` is compact but easy to miss in debugging.
- Study notes: compile-time stubs only cover the top-level alloc/free and DPM helpers; the rest of the prototypes are always present because they are used within the RDMA-enabled build.
