# Research: sources/bpf-next/fs/smb/server/transport_ipc.c

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/transport_ipc.c`
- Purpose: generic-netlink IPC bridge between the kernel ksmbd server and the userspace management daemon.
- Important symbols: `ksmbd_genl_family`/`ksmbd_genl_ops` define the netlink ABI; `ipc_msg_table` tracks in-flight request handles waiting for responses; `ipc_server_config_on_startup()` loads server configuration from userspace; `ipc_msg_send_request()` performs synchronous request/response exchange with timeout; high-level request helpers cover login, share config, tree connect, SPNEGO, and RPC operations; delayed `ipc_timer_work` sends heartbeats and resets the server if the daemon stops responding.
- Dependencies: generic netlink, `server_conf`, ID allocation via `ksmbd_ida`, transport setup helpers, share/session/tree/user structs, SMB protocol sizing helpers, and startup callbacks like `server_queue_ctrl_init_work()`.
- Integration role: control plane for authentication, share lookup, configuration loading, and RPC proxying; without it, the kernel server cannot resolve users/shares or maintain liveness with userspace.
- Risks: request validation depends on message-specific size checks in `ipc_validate_msg()`; response matching assumes `response_type == request_type + 1`; synchronous waits can fail due to timeout or type mismatch; reconnect logic deliberately replaces an old daemon after failed heartbeat.
- Study notes: map the event enum to request helpers; startup path is especially important because it sets protocol bounds, interface bindings, credit limits, and IPC timeout semantics.
