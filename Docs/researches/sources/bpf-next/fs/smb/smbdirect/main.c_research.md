# Research: sources/bpf-next/fs/smb/smbdirect/main.c

Source group: `group-003672-8a1a65be5eea`
Grouped report: `Docs/researches/groups/group-003672-8a1a65be5eea_research.md`

## `sources/bpf-next/fs/smb/smbdirect/main.c`
- Purpose: module init/exit and global workqueue provisioning.
- Important symbols/configuration: `smbdirect_module_init()`, `smbdirect_module_exit()`, `smbdirect_globals`. Workqueues are split by role: `accept`, `connect`, `idle`, `refill`, `immediate`, `cleanup`.
- Dependencies: Linux module API, workqueue API, `smbdirect_devices_init()/exit()`.
- Integration role: establishes the execution environment every socket instance inherits through `smbdirect_socket_init()`.
- Risks: init/exit order matters because sockets borrow pointers to global workqueues; cleanup queue is `WQ_MEM_RECLAIM|WQ_HIGHPRI`, reflecting how teardown must still progress under pressure.
- Study notes: the workqueue split explains many later `queue_work()` choices in socket/connection code.
