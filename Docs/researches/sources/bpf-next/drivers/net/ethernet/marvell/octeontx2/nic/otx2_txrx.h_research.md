# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_txrx.h

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_txrx.h`
- Purpose: shared TX/RX constants, queue structs, and function prototypes for the OcteonTX2 NIX datapath.
- Important symbols: `struct otx2_snd_queue`, `otx2_cq_queue`, `otx2_pool`, `otx2_qset`, `sg_list`; sizing macros such as `RCV_FRAG_LEN()`, `OTX2_MAX_FRAGS_IN_SQE`, `MAX_XDP_MTU`; `otx2_iova_to_phys()` for optional IOMMU translation.
- Dependencies: kernel networking, IOMMU, VLAN, and XDP socket headers.
- Integration role: defines the in-memory queue state consumed by `otx2_txrx.c`, QoS SQ setup, representor NAPI setup, and XSK zero-copy handling.
- Risks: queue structs are cacheline aligned and hot-path sensitive; any field ordering changes can affect performance and assumptions elsewhere. `OTX2_MAX_FRAGS_IN_SQE` bounds scatter-gather handling across multiple modules.
- Study notes: map the queue fields to their users in `otx2_txrx.c` before changing any layout.
