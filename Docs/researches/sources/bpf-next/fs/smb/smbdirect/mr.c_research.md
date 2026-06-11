# Research: sources/bpf-next/fs/smb/smbdirect/mr.c

Source group: `group-003672-8a1a65be5eea`
Grouped report: `Docs/researches/groups/group-003672-8a1a65be5eea_research.md`

## `sources/bpf-next/fs/smb/smbdirect/mr.c`
- Purpose: client-side fast memory registration lifecycle for SMB Direct RDMA read/write buffers.
- Important symbols/configuration: `smbdirect_connection_create_mr_list()`, `smbdirect_connection_register_mr_io()`, `smbdirect_mr_io_fill_buffer_descriptor()`, `smbdirect_connection_deregister_mr_io()`. MR count is `responder_resources * 2`; MR type comes from negotiated/device-selected `sc->mr_io.type`.
- Dependencies: IB MR APIs (`ib_alloc_mr`, `ib_map_mr_sg`, `IB_WR_REG_MR`, `IB_WR_LOCAL_INV`), scatterlists, krefs, mutexes, socket cleanup on failure.
- Integration role: turns local buffers into remote-accessible descriptors for upper SMB read/write commands, then recovers or destroys registrations safely.
- Risks: state machine is subtle (`READY -> REGISTERED -> INVALIDATED/ERROR/DISABLED`), and lifetime spans both connection ownership and active registration ownership through `kref`; local invalidation path sleeps and re-locks.
- Study notes: this code is distinct from `rw.c`; `mr.c` prepares descriptors for peer-initiated RDMA, while `rw.c` performs local RDMA operations against peer-provided descriptors.
