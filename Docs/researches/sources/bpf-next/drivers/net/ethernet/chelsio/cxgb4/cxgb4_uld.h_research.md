# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_uld.h

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_uld.h`
- Purpose: major public ABI for Chelsio ULDs, including TID/EOTID management, filter async contexts, low-level resource descriptors, and registration callbacks.
- Important symbols/config: TID helpers and `struct tid_info`; inline EOTID allocation/free helpers; `struct filter_ctx`; kTLS refcount wrapper `struct chcr_ktls`; `enum cxgb4_uld`, `enum cxgb4_tx_uld`, `enum cxgb4_state`, `enum cxgb4_control`; `struct cxgb4_lld_info` passed to ULDs; `struct cxgb4_uld_info` callback table; many exported helper prototypes for filters, tx, mtu selection, TPTE reads, BAR2 queue register lookup.
- Dependencies: heavy coupling to adapter internals, SGE queueing, TLS/IPsec conditional APIs, filter subsystem, l2t, PCI/netdevice types.
- Integration role: the contract between the base NIC driver and all attached offload subsystems; also provides helper APIs used by sibling cxgb4 modules.
- Risks: this ABI is wide and stateful; many fields in `cxgb4_lld_info` expose hardware semantics directly, so version drift between core and ULD would be dangerous.
- Study notes: distinguish between connection TIDs, filter TIDs, server TIDs, and ETHOFLD TIDs; they are all managed from the same `tid_info` but serve different subsystems.
