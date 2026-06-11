# Research: sources/bpf-next/include/linux/qed/rdma_common.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/qed/rdma_common.h`
Shared RDMA firmware-facing constants and tiny wire structs for SRQ identity/producer state. The important symbols are resource maxima, page/WQE sizing, `RDMA_TASK_TYPE`, and little-endian ABI structs `rdma_srq_id` and `rdma_srq_producers`; risks are strict ABI/endianness dependence and reliance on external macros like `MAX_NUM_VPORTS*` and `PROTOCOLID_ROCE`.
