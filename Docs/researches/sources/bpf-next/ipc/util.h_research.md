# Research: sources/bpf-next/ipc/util.h

Source group: `group-003897-e4dd596e4a79`
Grouped report: `Docs/researches/groups/group-003897-e4dd596e4a79_research.md`

## `sources/bpf-next/ipc/util.h`
- Purpose: shared IPC utility interface and inline helpers for SysV IPC object IDs, permissions, refcount/RCU lifetime, and optional compat/proc helpers.
- Important symbols/config: `IPCMNI_SHIFT`, `IPCMNI_EXTEND_SHIFT`, `ipcid_to_idx()`, `ipcid_to_seqx()`, `ipcid_seq_max()` define ID packing. `CONFIG_SYSVIPC_SYSCTL` switches between runtime and fixed IPCMNI sizing. `struct ipc_params` and `struct ipc_ops` define the common `ipcget()` contract. `CONFIG_SYSVIPC`, `CONFIG_PROC_FS`, `CONFIG_COMPAT`, and `CONFIG_ARCH_WANT_IPC_PARSE_VERSION` expose conditional APIs.
- Dependencies: includes namespace, PID, IPC, compat, and syscall headers; exported prototypes tie into sem/msg/shm implementations and compat syscall shims.
- Integration role: `util.c` implements most non-inline declarations here, while sem/msg/shm code consume these helpers to share allocation, lookup, permission, and procfs logic.
- Risks: many functions document preconditions instead of enforcing them, especially lock requirements for `ipc_addid()`, `ipc_rmid()`, `ipc_set_key_private()`, and `ipc_valid_object()`. Misuse would create hard-to-debug races rather than immediate failures.
- Study notes: the inline helpers are small but semantically important: `ipc_unlock()` couples object unlock with `rcu_read_unlock()`, and `ipc_get_maxidx()` intentionally trusts cached state instead of scanning.
