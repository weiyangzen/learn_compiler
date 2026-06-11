# Research: sources/bpf-next/drivers/misc/sgi-xp/xpc_channel.c

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-xp/xpc_channel.c`
- Purpose: channel-level XPC state machine for open/close handshakes, send/receive operations, disconnect teardown, and worker-kthread orchestration triggers.
- Important symbols/config: `xpc_process_connect()`, `xpc_process_disconnect()`, `xpc_process_openclose_chctl_flags()`, `xpc_connect_channel()`, `xpc_process_sent_chctl_flags()`, `xpc_disconnect_channel()`, `xpc_allocate_msg_wait()`, send entrypoints `xpc_initiate_send()`/`xpc_initiate_send_notify()`, delivery path `xpc_deliver_payload()` and `xpc_initiate_received()`.
- Dependencies: depends on `xpc_arch_ops` for all architecture-specific control-message transport and payload queue manipulation; uses `xpc_registrations`, partition/channel structures, and many flag macros from `xpc.h`.
- Integration role: generic protocol engine shared across architectures; actual wire/memory movement is delegated to arch ops.
- Risks: lock discipline is subtle and explicitly spans blocking arch callbacks by temporarily dropping channel locks; disconnect logic must coordinate flags, callouts, kthreads, and references; delayed chctl replay is easy to misunderstand.
- Study notes: the open handshake is symmetric and progresses through `OPENREQUEST -> OPENREPLY -> OPENCOMPLETE`; disconnect teardown is reference-count driven and only finalizes once both kthreads and queue references drain.
