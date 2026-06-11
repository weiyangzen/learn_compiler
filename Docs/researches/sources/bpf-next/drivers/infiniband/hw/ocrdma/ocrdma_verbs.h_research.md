# Research: sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_verbs.h

Source group: `group-002005-8264556680fa`
Grouped report: `Docs/researches/groups/group-002005-8264556680fa_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_verbs.h`
- **Purpose:** Public intra-driver verbs header for OCRDMA; exposes the entry points likely wired into `ib_device_ops` elsewhere.
- **Important symbols/configuration:** Prototypes for send/recv/CQ verbs, device/port queries, ucontext/PD/QP/CQ/SRQ lifecycle, and MR registration/allocation (`ocrdma_get_dma_mr`, `ocrdma_reg_user_mr`, `ocrdma_alloc_mr`, `ocrdma_map_mr_sg`).
- **Dependencies / integration / risks / study notes:** Pulls RDMA core types via included callers rather than locally; this file is the contract boundary between OCRDMA registration code and the large implementation in `ocrdma_verbs.c`. Study it as the minimal map of what the driver exports to the RDMA core.
