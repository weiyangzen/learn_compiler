# Research: sources/bpf-next/drivers/infiniband/hw/qedr/qedr_hsi_rdma.h

Source group: `group-002005-8264556680fa`
Grouped report: `Docs/researches/groups/group-002005-8264556680fa_research.md`

## `sources/bpf-next/drivers/infiniband/hw/qedr/qedr_hsi_rdma.h`
- **Purpose:** Hardware/firmware interface definition for QED RDMA objects: CQEs, WQE formats, SRQ elements, doorbell payloads, and packed bitfields.
- **Important symbols/configuration:** `union rdma_cqe`, requester/responder/common CQE structs and status enums, SQ WQE families (`rdma_sq_send_wqe`, `rdma_sq_rdma_wqe`, `rdma_sq_fmr_wqe`, `rdma_sq_local_inv_wqe`, bind/atomic variants), and doorbell data structs `rdma_pwm_val16_data` / `rdma_pwm_val32_data`.
- **Dependencies / integration / risks / study notes:** Depends on `linux/qed/rdma_common.h` and is effectively a binary ABI contract with firmware; every field is endian-annotated and bit-packed. Treat it as layout-critical: any padding or semantic mismatch would break CQ/WQE decode logic in verbs code.
