# Research: sources/bpf-next/include/uapi/asm-generic/ipcbuf.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/ipcbuf.h`
- Purpose: generic `ipc64_perm` definition shared by SysV IPC ABIs.
- Important symbols/config: struct contains key/uid/gid/mode/seq plus padding and unused fields sized for cross-arch stability.
- Dependencies/integration: reused by message queue, semaphore, and shared-memory UAPI structs.
- Risks/study notes: padding is intentional ABI, not dead space; consumers must not repack it.
