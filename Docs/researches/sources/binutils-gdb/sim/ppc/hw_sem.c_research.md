# Research: sources/binutils-gdb/sim/ppc/hw_sem.c

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/hw_sem.c`
- Purpose: optional SysV semaphore-backed device exposing a 3-register lock/unlock/count interface to the guest.
- Important symbols: `hw_sem_device` stores key, semaphore id, initial value, and mapped physical base; `hw_sem_init_data` creates or opens the semaphore; `hw_sem_io_read_buffer` performs GETVAL / lock (`semop -1`) / unlock (`semop +1`) depending on offset.
- Configuration/dependencies: compiled only with `HAVE_SYSV_SEM`; requires `key` and `value` properties and a `reg` mapping; uses `<sys/ipc.h>`, `<sys/sem.h>`.
- Integration role: device descriptor `"sem"` lets guest software synchronize with a host SysV semaphore.
- Risks/study notes: attach callback checks `if (nr_bytes == 12) error("invalid size")`, which looks inverted given the documented 12-byte layout; all accesses must be 4-byte aligned/4 bytes wide; comments say reads return current/resulting count, but there is no write handler at all.
