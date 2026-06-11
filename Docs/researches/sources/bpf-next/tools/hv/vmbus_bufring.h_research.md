# Research: sources/bpf-next/tools/hv/vmbus_bufring.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/hv/vmbus_bufring.h`
- Shared ABI/layout header for the userspace VMBus ring implementation. It defines packed channel packet headers, IC negotiation headers, the `vmbus_bufring` shared-memory layout, and small inline availability helpers.
- Important symbols: `struct vmbus_bufring`, `struct vmbus_br`, `struct vmbus_chanpkt_hdr`, `struct icmsg_hdr`, `ICMSG_NEGOTIATE_PKT_SIZE()`, `vmbus_br_availwrite()`, and `vmbus_br_availread()`.
- Study note: this header is the binary contract between the UIO-mapped memory region and `hv_fcopy_uio_daemon`. Any padding/layout mismatch would break ring parsing.
