# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/ipoib.h

Source group: `group-001981-12cddfab4ddf`
Grouped report: `Docs/researches/groups/group-001981-12cddfab4ddf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/ipoib.h`
- Purpose: internal definitions for HFI1 IPoIB support, mainly transmit queue/request structures and prototypes connecting the netdevice-facing layer to HFI1 SDMA/iowait infrastructure.
- Important symbols/configuration: `union hfi1_ipoib_flow`; `struct ipoib_txreq`; `struct hfi1_ipoib_circ_buf`; `struct hfi1_ipoib_txq`; `struct hfi1_ipoib_dev_priv`; helper `hfi1_ipoib_priv()`.
- Dependencies: Linux netdevice/SKB types, RDMA netdevice integration, `hfi.h`, `iowait.h`, `netdev.h`, and IB verbs types.
- Integration role: defines the per-netdevice private state and per-TXQ machinery used by the actual IPOIB implementation elsewhere. The visible design couples each TX queue to an `sdma_engine`, an `iowait`, a flow-tracking field, and a completion ring reaped by NAPI.
- Risks: ring bookkeeping (`sent_txreqs`, `complete_txreqs`, `head`, `tail`, `avail`) is performance-sensitive and likely concurrency-heavy in implementation; `union hfi1_ipoib_flow` is packed and bit-compact, so users must preserve layout assumptions; the header exposes only structure contracts, not enforcement.
- Study notes: this file is mostly data-model scaffolding. The key takeaway is that IPOIB send is built on the same SDMA/iowait primitives as the rest of HFI1, with separate per-queue flow state and NAPI-assisted completion handling.
