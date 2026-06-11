# Research: sources/bpf-next/include/uapi/rdma/rdma_user_ioctl.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/rdma_user_ioctl.h`
Top-level ioctl header for RDMA misc char-device interfaces, aggregating `ib_user_mad.h`, `hfi1_ioctl.h`, and `rdma_user_ioctl_cmds.h`. Important symbols are the legacy alias `IB_IOCTL_MAGIC`, UMAD ioctls (`IB_USER_MAD_*`), and HFI1-specific ioctls (`HFI1_IOCTL_*`) all keyed off `RDMA_IOCTL_MAGIC`. Integration role is the classic ioctl entry surface for non-uvverbs RDMA devices; risk is multiplexing unrelated subsystems under one magic with permanently assigned command numbers.
