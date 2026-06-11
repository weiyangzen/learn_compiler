# Research: sources/bpf-next/include/uapi/rdma/ib_user_ioctl_cmds.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/ib_user_ioctl_cmds.h`
Defines the generic object/method/attribute ID namespace for modern RDMA uverbs ioctls. Important symbols are `UVERBS_ID_NS_MASK`, `UVERBS_ID_NS_SHIFT`, the default object enums (`UVERBS_OBJECT_*`), and many attribute-ID enums for create/destroy/query flows across device, CQ, QP, SRQ, WQ, MR, DM, DMAH, counters, and GID queries. Integration role is the shared numbering contract that vendor files extend; risk is extremely high ABI sensitivity because reordering enums or reusing IDs breaks ioctl decoding.
