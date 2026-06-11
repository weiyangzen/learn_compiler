# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_context.c

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_context.c`
- Purpose: owns VMCI context lifetime and per-context state: global CID registry, datagram queues, doorbell registration/pending state, notifier subscriptions, checkpoint import/export, and privilege/ownership queries.
- Important symbols: `ctx_list` is the global RCU-protected context list guarded by `ctx_list.lock`; `vmci_ctx_create/get/put/destroy` implement kref-based lifetime; `vmci_ctx_enqueue_datagram` and `vmci_ctx_dequeue_datagram` manage per-context datagram queues and notify/waitqueue wakeups; `vmci_ctx_notify_dbell` bridges doorbell signaling into guest/host delivery paths.
- Dependencies: relies on `vmci_handle_arr_*` for queue-pair/doorbell handle sets, `vmci_datagram_dispatch` for event delivery, `vmci_dbell_*` for doorbell privilege checks and host callbacks, `vmci_qp_broker_*` for queue-pair cleanup, and Linux RCU/kref/waitqueue primitives.
- Integration role: central authority for whether a VM/host context exists and what resources are attached to it; used by routing, datagram delivery, doorbell notification, host ioctl handling, and queue-pair broker cleanup.
- Risks: mixed locking domains are subtle (`ctx_list.lock`, per-context `lock`, RCU, kref); some helpers allocate with `GFP_ATOMIC` under locks; `vmci_ctx_rcv_notifications_get` currently hands back only doorbells (`qp_handle_array` forced `NULL`); `event_hnd` parameter is unused here, suggesting ABI compatibility baggage rather than active behavior.
- Study notes: follow teardown carefully in `ctx_free_ctx` because it is the convergence point for notifier events, queue-pair detach, datagram freeing, notify-page unmapping, and cred release.
