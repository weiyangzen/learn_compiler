# Research: sources/bpf-next/ipc/mqueue.c

Source group: `group-003896-9f1625317c33`
Grouped report: `Docs/researches/groups/group-003896-9f1625317c33_research.md`

## `sources/bpf-next/ipc/mqueue.c`
- Purpose: full POSIX message queue implementation, including its pseudo-filesystem, queue storage, send/receive syscalls, notification, polling, compat support, and namespace mount setup.
- Important symbols/config: `mqueue_inode_info`, `ext_wait_queue`, RB-tree priority storage via `posix_msg_tree_node`, `MQ_BARRIER` commentary, `mqueue_file_operations`, `mqueue_fs_type`, and syscall helpers `do_mq_timedsend`, `do_mq_timedreceive`, `do_mq_notify`, `do_mq_getsetattr`.
- Dependencies: VFS/superblock/fs_context APIs, namespace and mount management, netlink for `SIGEV_THREAD`, accounting via `ucounts`/`RLIMIT_MSGQUEUE`, audit, compat glue, and shared `mq_lock`.
- Integration role: serves both as an IPC ABI implementation and as the backing filesystem for `/dev/mqueue`-style namespace-local queue objects; initialization wires in sysctls and registers the filesystem.
- Risks: locking is subtle: queue spinlock plus wake_q plus lockless state checks rely on explicit release/acquire rules; notification ownership and netlink cookie lifetime are easy places for races; queue memory accounting mixes message bytes with worst-case tree-node overhead.
- Study notes: follow three threads separately: filesystem lifecycle (`mqueue_get_inode`, mount/context ops), queue data structure (`msg_insert`, `msg_get`), and pipelined blocking wakeup logic (`wq_sleep`, `pipelined_send`, `pipelined_receive`).
