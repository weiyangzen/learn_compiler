# Research: sources/bpf-next/include/linux/qed/qed_rdma_if.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/qed_rdma_if.h`
Large RDMA/iWARP/RoCE client interface defining device/port capability structs, queue pair/CQ/SRQ/TID parameter structs, connection-management event types, LL2 packet wrappers for RoCE, and the `qed_rdma_ops` API. Important symbols are `qed_rdma_device`, `qed_rdma_port`, `qed_rdma_create_qp_in/out_params`, `qed_rdma_modify_qp_in_params`, `qed_iwarp_*` CM structs, `qed_roce_ll2_packet`, and the many `rdma_*`, `ll2_*`, and `iwarp_*` operation pointers. Dependencies are `qed_if.h`, `qed_ll2_if.h`, and `rdma_common.h`; this header is the core contract between `qed` and upper RDMA stack code. Risks are high because the API mixes hardware resource management, transport-specific semantics, and async events; study capability bits, QP modify flags, and LL2/iWARP CM boundaries carefully before tracing failures.
