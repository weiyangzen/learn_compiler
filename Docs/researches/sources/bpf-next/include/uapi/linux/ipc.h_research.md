# Research: sources/bpf-next/include/uapi/linux/ipc.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/ipc.h`
Purpose: common SysV IPC UAPI definitions shared by sem/msg/shm APIs. Important symbols: `IPC_PRIVATE`, legacy `struct ipc_perm`, creation flags `IPC_CREAT/EXCL/NOWAIT`, control ops `IPC_RMID/SET/STAT/INFO`, version bits `IPC_OLD/IPC_64`, syscall op numbers, and `IPCCALL(version, op)`. Dependencies/integration: includes `<asm/ipcbuf.h>` for the current `ipc64_perm`; used by libc wrappers and architecture syscall multiplexing. Risks/study notes: header preserves obsolete/compat structures and DIPC-reserved bits, so implementation study should separate live ABI from historical baggage.
