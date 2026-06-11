# Research: sources/bpf-next/ipc/namespace.c

Source group: `group-003896-9f1625317c33`
Grouped report: `Docs/researches/groups/group-003896-9f1625317c33_research.md`

## `sources/bpf-next/ipc/namespace.c`
- Purpose: IPC namespace creation, reference/lifetime management, proc-ns operations, and deferred teardown.
- Important symbols/config: `create_ipc_ns`, `copy_ipcs`, `free_ipcs`, `put_ipc_ns`, `ipcns_operations`, `free_ipc_work`, and the `free_ipc_list` llist.
- Dependencies: namespace core (`ns_common`, proc_ns, nsproxy), mq mount handling, SysV IPC init/exit hooks, sysctl setup/retire functions, and `mq_lock`.
- Integration role: orchestrates all IPC namespace subcomponents: mqueue mount, mq/sysvipc sysctls, msg/sem/shm init, ns tree registration, and delayed final free after an RCU grace period.
- Risks: teardown is intentionally asynchronous to avoid synchronous `synchronize_rcu()` cost on unmount paths; correctness depends on ordering among `mq_clear_sbinfo`, ns tree removal, workqueue execution, and namespace refcount transitions.
- Study notes: this is the subsystem-level lifecycle file; read it before studying `mqueue.c`, `msg.c`, `sem.c`, or `shm.c` in namespace context.
