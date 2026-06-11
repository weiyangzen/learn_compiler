# Research: sources/bpf-next/ipc/shm.c

Source group: `group-003896-9f1625317c33`
Grouped report: `Docs/researches/groups/group-003896-9f1625317c33_research.md`

## `sources/bpf-next/ipc/shm.c`
- Purpose: SysV shared memory implementation for segment creation/control, attach/detach, destruction, locking, namespace teardown, compat paths, and proc reporting.
- Important symbols/config: `shmid_kernel`, `shm_file_data`, flags `SHM_DEST`/`SHM_LOCKED`, file wrappers `shm_file_operations` and `shm_vm_ops`, creation path `newseg`, attach path `do_shmat`, detach path `ksys_shmdt`, and orphan cleanup `shm_destroy_orphaned`.
- Dependencies: IPC ID layer, shmem/hugetlb backing files, mmap/VMA operations, namespace tracking, security hooks, usercopy, and creator-linked lists via task state.
- Integration role: bridges SysV shm IDs to actual file-backed VM objects; segment lifetime spans namespace tables, creator lists, VMA callbacks, and underlying files.
- Risks: object lifetime is intricate because shm segments survive creator exit, can be marked for deferred destroy, and are wrapped in clone files for mmap/remap paths; attach/detach counts, `shm_rmid_forced`, and creator list removal all interact.
- Study notes: follow the segment lifecycle end to end: `newseg` -> `do_shmat`/VMA open-close -> `do_shm_rmid`/`shm_destroy`; the wrapper file/VMA layer is the key abstraction.
