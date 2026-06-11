# Research: sources/bpf-next/include/uapi/asm-generic/sembuf.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/sembuf.h`
- Purpose: generic SysV semaphore-set descriptor ABI.
- Important symbols/config: `struct semid64_ds` with `ipc64_perm`, time fields split by `__BITS_PER_LONG`, `sem_nsems`, and spare fields.
- Dependencies/integration: part of SysV IPC UAPI alongside `ipcbuf.h`.
- Risks/study notes: endian/time reconstruction comments matter for compat handling.
