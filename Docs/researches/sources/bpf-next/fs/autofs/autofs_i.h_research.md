# Research: sources/bpf-next/fs/autofs/autofs_i.h

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/autofs/autofs_i.h`
Purpose: internal autofs header defining mount-wide and dentry-wide state, ioctl ranges, helper APIs, and small inline utilities. Key structs are `autofs_info`, `autofs_wait_queue`, and `autofs_sb_info`, with flags such as `AUTOFS_INF_PENDING`, `AUTOFS_INF_EXPIRING`, and `AUTOFS_SBI_CATATONIC` governing expiry and daemon communication. Integration is broad across all autofs `.c` files and VFS dentry management; risks are lock-order/RCU assumptions around `lookup_lock`, `fs_lock`, wait queues, and managed-dentry flag manipulation.
