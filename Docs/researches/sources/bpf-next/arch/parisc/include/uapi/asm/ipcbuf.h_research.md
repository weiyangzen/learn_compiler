# Research: sources/bpf-next/arch/parisc/include/uapi/asm/ipcbuf.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/ipcbuf.h`
Purpose: user ABI for PA-RISC `ipc64_perm`.

Important symbols/configuration:
- Struct mirrors kernel IPC permission state with width/padding choices to keep 32/64-bit compatibility.
- `seq` is `unsigned short` plus padding to normalize size.

Dependencies/integration:
- Used by SysV IPC message/sem/shm UAPI structs.

Risks/study notes:
- Layout compatibility across 32/64-bit is the main concern.
