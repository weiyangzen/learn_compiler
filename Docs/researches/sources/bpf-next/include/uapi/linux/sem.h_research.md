# Research: sources/bpf-next/include/uapi/linux/sem.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/sem.h`
- Purpose: SysV semaphore UAPI definitions.
- Important symbols/config: `SEM_UNDO`, `GET*`/`SET*`/`SEM_STAT*` commands, `struct sembuf`, `union semun`, `struct seminfo`, and default limits `SEMMNI`, `SEMMSL`, `SEMOPM`, `SEMVMX`.
- Dependencies/integration: builds on `linux/ipc.h` and architecture `asm/sembuf.h` for 64-bit data structures.
- Risks: `struct semid_ds` is marked obsolete and contains kernel-internal pointer fields only for compatibility; modern code should prefer the 64-bit variants from included asm header.
- Study notes: `SEMOPM` comment explains why the default is conservative due to kernel allocation fragmentation risk.
