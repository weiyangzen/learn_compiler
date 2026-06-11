# Research: sources/bpf-next/include/uapi/rdma/ib_user_ioctl_verbs.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/ib_user_ioctl_verbs.h`
Builds higher-level generic uverbs semantics on top of the command namespace: access flags, QP/WQ/SRQ types, flow-action ESP structs, query-port extensions, driver IDs, GID entry layouts, and related enums. Dependencies are `<linux/types.h>` and `<rdma/ib_user_verbs.h>`, with `RDMA_UAPI_PTR` abstracting pointer transport as `__aligned_u64`. Integration role is feature vocabulary for modern ioctl-based verbs; risks center on overlapping legacy/new APIs, optional access-flag ranges, and variable semantics controlled by comp-mask or feature bits.
