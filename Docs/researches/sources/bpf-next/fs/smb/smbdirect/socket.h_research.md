# Research: sources/bpf-next/fs/smb/smbdirect/socket.h

Source group: `group-003672-8a1a65be5eea`
Grouped report: `Docs/researches/groups/group-003672-8a1a65be5eea_research.md`

## `sources/bpf-next/fs/smb/smbdirect/socket.h`
- Purpose: core internal data model for SMB Direct sockets, work items, credits, MR/RW helpers, logging, status enums, and inline utilities/macros.
- Important symbols/configuration: `enum smbdirect_socket_status`, `struct smbdirect_socket`, `struct smbdirect_send_io`, `struct smbdirect_recv_io`, `struct smbdirect_mr_io`, `struct smbdirect_rw_io`, `smbdirect_socket_init()`, `SMBDIRECT_CHECK_STATUS_*`, `SMBDIRECT_RDMA_CM_RETRY`, `SMBDIRECT_RDMA_CM_RNR_RETRY`.
- Dependencies: waitqueues, workqueues, krefs, mempool, RDMA RW API, and public `linux/smbdirect.h`.
- Integration role: this header defines nearly all subsystem state and the invariants other files manipulate.
- Risks: many fields are shared across CQ callbacks, workqueues, and synchronous callers; the header-level macros embed logging and side effects, so misusing them changes control flow. `smbdirect_socket_init()` aggressively disables default work items to catch accidental execution.
- Study notes: understanding this struct layout is prerequisite for reading any `.c` file; pay special attention to the three independent subsystems inside it: connection/keepalive, send/recv crediting, and MR/RDMA-read-write support.
