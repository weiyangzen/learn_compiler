# Research: sources/bpf-next/include/linux/ipc.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/ipc.h`
Purpose: internal kernel representation of SysV IPC permissions and lifetime metadata. Key symbols: `struct kern_ipc_perm` with lock, deletion flag, ID/key/UID/GID/mode fields, LSM `security`, hash-table linkage, RCU head, and `refcount_t`. Dependencies: spinlocks, kuid/kgid types, rhashtable, RCU, and refcounting; this is clearly meant for in-kernel IPC objects rather than UAPI exposure. Risks/study notes: the struct is cacheline-aligned and randomized, so external code should not rely on layout; concurrency discipline is central because the object mixes lock-based, RCU, and refcount lifetime management.
