# Research: sources/bpf-next/fs/smb/server/transport_rdma.h

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/transport_rdma.h`
- Purpose: compile-time RDMA transport interface and SMB Direct I/O size limits.
- Important symbols/configuration: `SMBD_DEFAULT_IOSIZE`, min/max I/O sizes; feature-gated APIs under `CONFIG_SMB_SERVER_SMBDIRECT`; fallback inline stubs when RDMA is disabled.
- Dependencies: includes `linux/smbdirect.h` and references `struct net_device` / `struct ksmbd_transport`.
- Integration role: isolates RDMA callers from config differences and centralizes transport-wide I/O bounds.
- Risks: callers must tolerate stubbed `0`/`false` returns when RDMA support is not built.
- Study notes: the header shows that SMB Direct is optional server functionality, not a mandatory transport path.
