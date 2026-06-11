# Research: sources/bpf-next/include/uapi/rdma/rdma_user_ioctl_cmds.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/rdma_user_ioctl_cmds.h`
Defines the generic modern RDMA ioctl transport format itself: `RDMA_IOCTL_MAGIC`, `RDMA_VERBS_IOCTL`, attribute flags, `ib_uverbs_attr`, and `ib_uverbs_ioctl_hdr`. This is the low-level serialization contract underpinning object/method/attribute-based uverbs. Risks are fundamental: any layout or flag semantic change breaks every modern ioctl consumer, and attributes overload `data` for pointers, inline values, IDs, arrays, and FDs.
