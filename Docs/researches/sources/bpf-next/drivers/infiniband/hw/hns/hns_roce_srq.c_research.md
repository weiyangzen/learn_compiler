# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_srq.c

Source group: `group-001989-6ace521efa5e`
Grouped report: `Docs/researches/groups/group-001989-6ace521efa5e_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_srq.c`
- Purpose: shared receive queue allocation, event delivery, buffer/index management, DB record support, and SRQC programming.
- Important symbols/configuration: `hns_roce_create_srq()` stages parameter validation, buffer allocation, DB setup, SRQN allocation, and SRQC creation; `alloc_srq_idx()` and `alloc_srq_wqe_buf()` build two MTR-backed regions; `alloc_srq_db()` conditionally enables recorded doorbells for user or kernel SRQs; `hns_roce_srq_event()` does xarray lookup plus refcount-safe callback dispatch.
- Dependencies: uses IDA/xarray, command mailbox/HW `write_srqc`, MTR helpers, DB helpers, and RDMA udata validation APIs.
- Integration role: optional feature path gated by `HNS_ROCE_CAP_FLAG_SRQ`; registration is enabled from `hns_roce_main.c`.
- Risks: userspace/kernel behavior diverges for reserved SGE handling on HIP08; cleanup order matters because SRQC destruction waits on outstanding event refs; DB capability/request bit handling uses separate request and response flags that are easy to confuse.
- Study notes: the SRQ object is structurally similar to QP receive-side provisioning but simplified. Focus on the dual-buffer model: index queue plus WQE buffer.
