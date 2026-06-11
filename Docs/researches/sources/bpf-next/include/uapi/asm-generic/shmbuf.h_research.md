# Research: sources/bpf-next/include/uapi/asm-generic/shmbuf.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/shmbuf.h`
- Purpose: generic SysV shared-memory descriptor and info ABI.
- Important symbols/config: `struct shmid64_ds` and `struct shminfo64`; uses `__BITS_PER_LONG` to split or inline time fields; includes creator/last-op PIDs and attachment counts.
- Dependencies/integration: relies on `ipc64_perm`, `posix_types`, and generic size types.
- Risks/study notes: like other SysV IPC structs, padding and split fields are deliberate ABI.
