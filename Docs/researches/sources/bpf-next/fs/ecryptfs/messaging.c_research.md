# Research: sources/bpf-next/fs/ecryptfs/messaging.c

Source group: `group-003562-6a4e9e358027`
Grouped report: `Docs/researches/groups/group-003562-6a4e9e358027_research.md`

## `sources/bpf-next/fs/ecryptfs/messaging.c`
- Purpose: kernel-side request/response transport state for communicating with `ecryptfsd` via per-user daemons and message-context pools.
- Important symbols/configuration: free/alloc lists of `ecryptfs_msg_ctx`, daemon hash keyed by effective UID, sequence counter `ecryptfs_msg_counter`, daemon lifecycle (`ecryptfs_spawn_daemon`, `ecryptfs_exorcise_daemon`), request send path (`ecryptfs_send_message_locked`, `ecryptfs_send_message`), response delivery (`ecryptfs_process_response`), waiter path (`ecryptfs_wait_for_response`), and subsystem lifecycle (`ecryptfs_init_messaging`, `ecryptfs_release_messaging`).
- Dependencies: list/hashlist primitives, mutexes, task wakeups, timeout scheduling, miscdev hooks declared in the shared header, and user namespace helpers for hashing current euid.
- Integration role: keystore PKI flows use this subsystem to ask userspace to encrypt/decrypt FEKs. It multiplexes outstanding requests through bounded message contexts and dispatches by effective user daemon.
- Risks: bounded context pool can exhaust under load; timeouts are interruptible and return `-ENOMSG`; daemon teardown drops queued messages; correctness depends on sequence/index validation and disciplined lock ordering across daemon and msg_ctx structures.
- Study notes: the design is intentionally per-user, not global. `ecryptfs_find_daemon_by_euid()` makes current effective UID the routing key, which matters for mounts and requests issued under different credentials.
