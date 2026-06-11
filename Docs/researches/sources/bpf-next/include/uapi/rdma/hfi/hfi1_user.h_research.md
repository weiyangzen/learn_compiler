# Research: sources/bpf-next/include/uapi/rdma/hfi/hfi1_user.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/hfi/hfi1_user.h`
Companion HFI1 userspace contract with software versioning, capability/status/event bitmasks, packet/header layouts, SDMA request formats, and user-register indices. Important symbols include `HFI1_USER_SWMAJOR/MINOR`, `HFI1_CAP_*`, `hfi1_status`, `sdma_req_info`, `hfi1_pkt_header`, and `enum hfi1_ureg`; it depends on `<rdma/rdma_user_ioctl.h>` for surrounding ioctl infrastructure. Integration role is protocol/runtime metadata shared after context setup; risks are bitfield interpretation, packed wire-header structs, and reliance on stable register numbering and version negotiation.
