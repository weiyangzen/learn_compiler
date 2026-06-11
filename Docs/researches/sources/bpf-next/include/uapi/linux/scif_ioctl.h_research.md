# Research: sources/bpf-next/include/uapi/linux/scif_ioctl.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/scif_ioctl.h`
- Purpose: ioctl ABI for Intel MIC SCIF endpoints, messaging, memory registration, DMA-like copies, and fencing.
- Important symbols/config: endpoint/port structs (`scif_port_id`, `scifioctl_connect`, etc.) and ioctl set `SCIF_*`.
- Dependencies/integration: pure ioctl header; user space talks to SCIF device files/endpoints using these descriptors.
- Risks: many members are raw user pointers encoded as `__u64`; 32/64-bit compat handling must be exact. Several structs mix signed offsets with unsigned lengths.
- Study notes: the API is transport-like plus registered-memory operations, closer to RDMA semantics than normal sockets.
