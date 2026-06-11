# Research: sources/bpf-next/include/uapi/rdma/efa-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/efa-abi.h`
Amazon EFA provider ABI: alloc-ucontext/pd, create CQ/QP/AH, extended query-device response, and a driver-specific MR query method namespace. Important symbols are capability bits (`EFA_QUERY_DEVICE_CAPS_*`, `EFA_ALLOC_UCONTEXT_CMD_SUPP_CAPS_*`), strict reserved-field naming/alignment guidance, and the `efa_query_mr_attrs`/`efa_mr_methods` enums that extend object-method IDs. Integration role is exposing EFA queue memory mapping and device capabilities through uverbs; risks are comp-mask/version negotiation, reserved-field zeroing expectations, and correct interpretation of provider-specific capability masks.
