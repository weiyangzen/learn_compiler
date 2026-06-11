# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/trace_rx.h

Source group: `group-001985-6da968b645f0`
Grouped report: `Docs/researches/groups/group-001985-6da968b645f0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_rx.h`
- Purpose: receive-path tracepoints for raw receive headers, receive interrupts, and MMU invalidate notifications.
- Important events: `hfi1_rcvhdr`, `hfi1_receive_interrupt`, and `hfi1_mmu_invalidate`.
- Dependencies/integration: uses RHF helpers and `hfi.h` types. `hfi1_rcvhdr` exposes `etype`, lengths, eager index, and error flags, which is useful when following TID RDMA packets across EXPECTED/EAGER/ERROR receive paths.
- Risks/study notes: diagnostic only, but especially valuable for TID RDMA because protocol behavior changes depending on `RHF_RCV_TYPE_EXPECTED` vs `RHF_RCV_TYPE_EAGER` during FECN/error fallback.
