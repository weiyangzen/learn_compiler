# Research: sources/bpf-next/fs/afs/rxrpc.c

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/rxrpc.c`
- Purpose: manages the RxRPC transport, call allocation/lifetime, synchronous and asynchronous call delivery, and callback-manager incoming calls.
- Important symbols/configuration: `afs_open_socket()`, `afs_close_socket()`, `afs_make_call()`, `afs_deliver_to_call()`, `afs_wait_for_call_to_complete()`, `afs_extract_data()`, incoming-call preallocation via `afs_charge_preallocation()`, callback ops `afs_rxrpc_callback_ops`.
- Dependencies: RxRPC kernel APIs, workqueues `afs_wq` and `afs_async_calls`, `afs_cm_incoming_call()`, YFS callback service ID, key handling, and server lookup by peer.
- Integration role: low-level transport substrate for all AFS/YFS RPCs, including outgoing request send/receive, state transitions, and incoming cache-manager RPC dispatch.
- Risks: call lifetime is intricate: refs can be owned by caller, async work item, RxRPC accept preallocation, and deferred free worker; state machine transitions must match RxRPC callbacks exactly; shutdown waits on `nr_outstanding_calls`.
- Study notes: understand `afs_call` from `internal.h` first, then read `afs_make_call()`, `afs_deliver_to_call()`, and the async wakeup path together.
