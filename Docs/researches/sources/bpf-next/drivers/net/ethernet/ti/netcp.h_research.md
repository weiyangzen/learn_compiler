# Research: sources/bpf-next/drivers/net/ethernet/ti/netcp.h

Source group: `group-002669-a38e9c1c2673`
Grouped report: `Docs/researches/groups/group-002669-a38e9c1c2673_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/netcp.h`
- Core public header for Keystone NETCP. It defines the interface object, module/plugin API, packet metadata passed through TX/RX hooks, address bookkeeping, TX pipes, and helper routines for PS data.
- Important symbols: `struct netcp_intf`, `struct netcp_module`, `struct netcp_packet`, `struct netcp_tx_pipe`, hook registration APIs, and `netcp_push_psdata()` / `netcp_align_psdata()`.
- Dependencies: netdev, TI Navigator DMA (`knav_dma`), and 64-bit stats helpers.
- Integration role: `netcp_core.c` implements the infrastructure declared here; external NETCP feature modules plug in through the `netcp_module` callbacks and hook APIs.
- Risks/study notes: `netcp_align_psdata()` returns the current misalignment remainder rather than obvious “bytes to add,” so callers need to interpret it carefully; `struct netcp_packet` mixes host-endian and device-endian views of PS data by contract.
