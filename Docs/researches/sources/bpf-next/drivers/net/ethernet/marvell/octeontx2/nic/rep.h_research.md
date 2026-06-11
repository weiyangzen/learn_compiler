# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/rep.h

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/rep.h`
- Purpose: representor-mode public declarations and per-representor state.
- Important symbols: `struct rep_dev`, `struct rep_stats`, `RVU_REP_VF_INITIALIZED`, `PCI_DEVID_RVU_REP`, and create/destroy/event API prototypes.
- Dependencies: pulls in `otx2_reg.h`, `otx2_txrx.h`, and `otx2_common.h` because representors reuse the standard datapath and resource structures.
- Integration role: defines the object stored in representor netdev private data and the hooks used by the PF-side driver.
- Risks: `rep_dev` contains both datapath and control-plane state; stats are split between cached counters and async mailbox polling.
- Study notes: use `rep_id` and `pcifunc` as the key identity fields when tracing representor queue mapping and event routing.
