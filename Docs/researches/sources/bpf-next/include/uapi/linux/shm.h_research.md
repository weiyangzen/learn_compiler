# Research: sources/bpf-next/include/uapi/linux/shm.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/shm.h`
- Purpose: SysV shared-memory UAPI definitions and defaults.
- Important symbols/config: default limits `SHMMIN/SHMMNI/SHMMAX/SHMALL`, attach/get flags `SHM_RDONLY`, `SHM_RND`, `SHM_HUGETLB`, hugepage encodings `SHM_HUGE_*`, ctl commands `SHM_LOCK/UNLOCK`, `SHM_STAT*`, and info structs.
- Dependencies/integration: includes `ipc.h`, `errno.h`, and hugepage encoding definitions from `asm-generic/hugetlb_encode.h`.
- Risks: obsolete `struct shmid_ds` is compatibility-only and contains pointer placeholders. Hugepage size selection is encoded into flag bits and must match hugetlb conventions.
- Study notes: comments explain why limit defaults are chosen just below overflow-prone maxima.
