# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/rep.c

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/rep.c`
- Purpose: representor driver for RVU eswitch mode, including representor netdevices, TC flower offload plumbing, devlink ports, NAPI/IRQ setup, and PF/VF event notification.
- Important symbols: `rvu_rep_create()/destroy()`, `rvu_rep_setup_tc()`, `rvu_rep_notify_pfvf()`, `rvu_rep_napi_init()`, `rvu_get_rep_cnt()`, and representor ndo ops like `rvu_rep_xmit()`.
- Dependencies: common OTX2 resources, mailbox event messages, devlink, TC flower offload via `otx2_setup_tc_cls_flower()`, and the shared datapath.
- Integration role: reuses the core OTX2 datapath but repackages queues as per-VF representor interfaces managed by an eswitch-style control plane.
- Risks: representor TC setup mutates the shared `priv` fields (`netdev`, `flags`, `pcifunc`, `flow_cfg`) before calling common TC code, so concurrency and context assumptions matter. `rvu_rep_mcam_flow_init()` allocates `flow_cfg` but its failure cleanup is shallow in the visible snippet.
- Study notes: read together with `rep.h`; representor mode is a thin adapter over the common mailbox/datapath, not a separate networking implementation.
