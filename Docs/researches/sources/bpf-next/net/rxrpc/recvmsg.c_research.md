# Research: sources/bpf-next/net/rxrpc/recvmsg.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/recvmsg.c`
- Purpose: implements userspace `recvmsg()` and kernel receive helpers. `rxrpc_notify_socket()` queues calls for attention, `rxrpc_recvmsg_oob()` prioritizes OOB delivery, `rxrpc_recvmsg_data()` copies/verifies DATA skbs while advancing the receive window, and `rxrpc_kernel_recv_data()` exposes the same machinery to kernel services.
- Integration/risk/study: depends on call/socket queues, `call->user_mutex`, deferred security verification (`call->security->verify_packet`), and terminal-state cmsg generation in `rxrpc_recvmsg_term()`. The lock/ref choreography is subtle: socket lock, `recvmsg_lock`, and call mutex are deliberately handed off and reacquired, and partial packet consumption state lives on the call across invocations.
