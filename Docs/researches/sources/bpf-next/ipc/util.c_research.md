# Research: sources/bpf-next/ipc/util.c

Source group: `group-003897-e4dd596e4a79`
Grouped report: `Docs/researches/groups/group-003897-e4dd596e4a79_research.md`

## `sources/bpf-next/ipc/util.c`
- Purpose: core SysV IPC helper implementation for sem/msg/shm object lifecycle, permission checks, ID allocation, procfs iteration, and RCU/refcount cleanup. It centralizes logic shared by `sys_msgget`, `sys_semget`, and `sys_shmget`.
- Important symbols/config: `ipc_init()` registers subsystem init via `device_initcall`; `ipc_init_ids()` sets up `rwsem`, `idr`, and key `rhashtable`; `ipc_addid()`, `ipc_rmid()`, `ipc_set_key_private()` manage object membership; `ipcget_*()` select create-vs-lookup flows; `ipcperms()` combines mode bits, ownership, capabilities, and LSM hook `security_ipc_permission()`. `CONFIG_PROC_FS`, `CONFIG_CHECKPOINT_RESTORE`, and `CONFIG_ARCH_WANT_IPC_PARSE_VERSION` gate notable paths.
- Dependencies: relies on `idr`, `rhashtable`, RCU, spinlocks, rwsems, procfs `seq_file`, audit hooks, namespaces, and security/capability helpers. Calls subsystem-specific ops via `struct ipc_ops`.
- Integration role: this is the common synchronization and lookup layer beneath higher-level semaphore/message/shared-memory code. `/proc/sysvipc/*` iteration is also built here through `ipc_init_proc_interface()` and `sysvipc_proc_seqops`.
- Risks: correctness depends on strict lock ordering and split lockless/locked phases; comments explicitly warn that objects become discoverable immediately after `idr` insertion, so partial initialization would be unsafe. `deleted` plus refcount/RCU protect RMID races, but misuse by callers would be subtle. `ipc_search_maxidx()` is performance-sensitive and only valid under `ids->rwsem`.
- Study notes: track the create path `ipcget()` -> `ipcget_new/public()` -> `ops->getnew()` / `ipc_check_perms()`. Also follow proc iteration: `start()` takes `rwsem`, `sysvipc_find_ipc()` acquires RCU + object lock, and `ipc_unlock()` drops both.
