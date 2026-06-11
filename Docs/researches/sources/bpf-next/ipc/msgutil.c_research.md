# Research: sources/bpf-next/ipc/msgutil.c

Source group: `group-003896-9f1625317c33`
Grouped report: `Docs/researches/groups/group-003896-9f1625317c33_research.md`

## `sources/bpf-next/ipc/msgutil.c`
- Purpose: shared low-level message allocation, user copy, and free helpers for message-based IPC plus definition of `init_ipc_ns` and `mq_lock`.
- Important symbols/config: `DEFINE_SPINLOCK(mq_lock)`, `init_ipc_ns`, `msg_msgseg`, `DATALEN_MSG`, `DATALEN_SEG`, `kmem_buckets *msg_buckets`, `load_msg`, `copy_msg`, `store_msg`, `free_msg`.
- Dependencies: slab allocators, `kmem_buckets`, security hooks for message objects, and usercopy.
- Integration role: foundational utility code used by both SysV message queues and POSIX mqueue-related namespace infrastructure.
- Risks: segmented message allocation/free must stay consistent across partial failures; copy helpers are usercopy-heavy and return mixed kernel-style error signaling (`ERR_PTR`, `-1`).
- Study notes: this file explains the physical layout of `struct msg_msg` payloads, which clarifies how `msg.c` and checkpoint/restore copy paths work.
