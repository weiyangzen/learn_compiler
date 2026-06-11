# Research: sources/bpf-next/include/uapi/linux/kcmp.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/kcmp.h`
Purpose: definitions for the `kcmp` process-resource comparison syscall. Important symbols: `enum kcmp_type` and `struct kcmp_epoll_slot` for `KCMP_EPOLL_TFD`. Dependencies/integration: only `<linux/types.h>`; userspace passes these values to compare whether two processes share file tables, VM, fs, etc. Risks/study notes: the enum is syscall ABI, so order is part of the contract.
