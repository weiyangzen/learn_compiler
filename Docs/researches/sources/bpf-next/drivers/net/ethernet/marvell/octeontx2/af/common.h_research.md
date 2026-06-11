# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/common.h

Source group: `group-002533-0d77d91815c3`
Grouped report: `Docs/researches/groups/group-002533-0d77d91815c3_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/common.h`
- Purpose: shared AF utility header with queue-memory helpers, queue sizing macros, NIX/NPA constants, link/channel numbering, scheduler enums, and common action encodings.
- Important symbols/config: `struct qmem`, `qmem_alloc()`, `qmem_free()`, `struct admin_queue`, `Q_SIZE_*`, `AQ_SIZE`, `NIX_RX_ACTIONOP_*`, `NIX_TX_ACTIONOP_*`, `NIX_INTF_{RX,TX}`, `NIX_LINK_*`, `NIX_CHAN_*`, and RSS/channel limits.
- Dependencies: includes `rvu_struct.h`; many mailbox and datapath headers depend on these constants.
- Integration role: this is the cross-cutting vocabulary layer shared by mailbox payloads, AQ management, and NPC/NIX/NPA code.
- Risks: `qmem_alloc()` adjusts `base`/`iova` for alignment after DMA allocation, so callers must pair it with `qmem_free()` exactly. Many macros assume power-of-two sizing and correct queue-type inputs.
- Study notes: `NIX_INTF_RX`/`NIX_INTF_TX` and channel/link macros are directly relevant when reading NPC rule installation and default steering behavior.
