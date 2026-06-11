# Research: sources/bpf-next/include/uapi/rdma/hfi/hfi1_ioctl.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/hfi/hfi1_ioctl.h`
Defines Intel HFI1 char-device ioctl payload layouts for context assignment, context/base info, and TID programming. The key structs (`hfi1_user_info`, `hfi1_ctxt_info`, `hfi1_tid_info`, `hfi1_base_info`) are explicitly ABI-frozen and heavily pointer-like via `__aligned_u64`. Integration role is low-level device/context bootstrap outside generic uverbs; risks are fixed-offset compatibility promises, shared-context coordination fields, and extensive mmap-address exchange between kernel and userspace.
