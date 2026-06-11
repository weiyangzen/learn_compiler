# Research: sources/bpf-next/fs/smb/server/transport_ipc.h

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/transport_ipc.h`
- Purpose: public interface for the IPC transport layer.
- Important symbols: request helpers for login/share/tree/SPNEGO/RPC, lifecycle hooks `ksmbd_ipc_init()`, `ksmbd_ipc_release()`, `ksmbd_ipc_soft_reset()`, and `KSMBD_IPC_MAX_PAYLOAD`.
- Dependencies: forward declarations for session/share/tree structs and IPC response structs defined elsewhere.
- Integration role: keeps higher-level server code decoupled from generic-netlink internals.
- Risks: several APIs return heap-allocated response buffers owned by callers; payload size limit is fixed at 4096.
- Study notes: use this header to identify every kernel-to-userspace dependency edge.
