# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/ipcbuf.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/ipcbuf.h`
Purpose: defines PowerPC `ipc64_perm` layout with explicit padding for IPC ABIs. Dependencies/integration: used by msg/sem/shm UAPIs; risk/study note: padding and 64-bit spare fields are deliberate compatibility space.
