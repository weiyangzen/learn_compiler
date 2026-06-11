# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_dmac_flt.c

Source group: `group-002541-5e177e8d914e`
Grouped report: `Docs/researches/groups/group-002541-5e177e8d914e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_dmac_flt.c`
- Wraps CGX/RPM mailbox operations for destination-MAC filter management: add, update, remove, and query maximum supported DMAC entries.
- Important symbols: `otx2_dmacflt_add()`, `otx2_dmacflt_remove()`, `otx2_dmacflt_update()`, `otx2_dmacflt_get_max_cnt()`, plus the PF-MAC special paths `*_pfmac()`.
- Dependencies: mailbox message types for MAC add/set/update/del/reset/max-entries; `flow_cfg->bmap_to_dmacindex` supplied by flow init code.
- Integration role: provides the hardware whitelist side of DMAC filtering, while `otx2_flows.c` tracks logical rule ownership and bitmap placement.
- Risks: index bookkeeping is critical; stale `bmap_to_dmacindex[]` values would target the wrong CGX/RPM slot. `otx2_dmacflt_do_remove()` ignores its `mac` argument entirely, so correctness depends solely on saved index state.
- Study notes: PF interface MAC uses “set/reset” semantics instead of generic add/remove; ordinary unicast filters use returned CGX/RPM indices that must be cached for later update/delete.
