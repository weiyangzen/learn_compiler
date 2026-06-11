# Research: sources/bpf-next/fs/smb/server/server.c

Source group: `group-003669-e8e093a8a44a`
Grouped report: `Docs/researches/groups/group-003669-e8e093a8a44a_research.md`

## `sources/bpf-next/fs/smb/server/server.c`
- Purpose: top-level ksmbd server lifecycle and request-dispatch engine: init/shutdown, control work, sysfs control class, per-request processing, transport callbacks, and global config ownership.
- Important symbols: global `server_conf`, `__handle_ksmbd_work()`, `__process_request()`, `queue_ksmbd_work()`, `server_ctrl_handle_init/reset`, `ksmbd_server_init`, and `ksmbd_server_exit`. Sysfs attributes are `stats`, `kill_server`, and `debug`.
- Dependencies: almost every subsystem: connection transport, session management, oplocks, crypto, IPC, workqueues, auth, stats, and protocol ops. It relies on per-connection `ops/cmds` tables set by SMB dialect code.
- Integration role: central orchestrator. It validates connection state, dispatches SMB commands, applies signing/encryption rules, manages server state transitions, and orders subsystem startup/shutdown.
- Risks: lifecycle ordering is critical. Initialization has a long unwind chain; shutdown must sequence proc/sysfs, transport, crypto, global file tables, inode hash, and deferred connection releases correctly. Request handling mixes sync and async paths and must always drop `tcon`, session refs, and connection request counts.
- Study notes: read this file after `smb2ops.c` and `smb2misc.c`; it shows how protocol-specific handlers plug into the generic worker pipeline.
