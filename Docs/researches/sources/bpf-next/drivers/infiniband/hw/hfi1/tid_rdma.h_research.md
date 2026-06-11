# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/tid_rdma.h

Source group: `group-001985-6da968b645f0`
Grouped report: `Docs/researches/groups/group-001985-6da968b645f0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/tid_rdma.h`
- Purpose: public header for the HFI1 TID RDMA subsystem. It defines protocol constants, per-request/per-flow state, overloaded `s_flags` bits, and exported entry points used by the rest of the driver.
- Important symbols/config: `TID_RDMA_{MIN,MAX}_SEGMENT_SIZE`, `TID_RDMA_MAX_PAGES`, `TID_RDMA_SEGMENT_SHIFT`, `HFI1_TID_RDMA_WRITE_CNT`, and circular helpers `CIRC_ADD/NEXT/PREV`. `MAX_FLOWS` users rely on power-of-two behavior.
- State model: `struct tid_rdma_params` holds negotiated local/remote capability; `struct tid_rdma_request` tracks segment windowing and progress; `struct flow_state` and `struct tid_rdma_flow` hold per-segment packet/TID metadata; `enum tid_rdma_req_state` and `enum tid_rnr_nak_state` encode protocol progress.
- Dependencies/integration: includes `common.h` and `linux/circ_buf.h`, references core HFI1/RVT types (`rvt_qp`, `rvt_swqe`, `rvt_ack_entry`, `hfi1_ctxtdata`, `tid_group`). This header is the contract between TID RDMA logic and the rest of RC send/receive code.
- Risks/study notes: the bit allocations in overloaded `s_flags` must stay synchronized with the base RVT/HFI1 flag layout comments; request/flow counters are interdependent and easy to misuse. `hfi1_setup_tid_rdma_wqe()` shows the admission gate for converting normal RDMA ops into TID RDMA.
