# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn20k.c

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn20k.c`
- Purpose: CN20K-specific NIC support: mailbox interrupt handling, PF↔VF mailbox fan-out, TC MCAM entry management, and CN20K-specific AQ programming for NPA/NIX.
- Important symbols: interrupt handlers `cn20k_pfaf_mbox_intr_handler()`, `cn20k_vfaf_mbox_intr_handler()`, `cn20k_pfvf_mbox_intr_handler()`; IRQ registration/enable/disable helpers; TC entry reorder helpers `cn20k_tc_update_mcam_table_add_req()` / `_del_req()` / `cn20k_tc_alloc_entry()`; CN20K AQ initializers `cn20k_aura_aq_init()`, `cn20k_pool_aq_init()`, `cn20k_sq_aq_init()`; `cn20k_init()` installs the `dev_hw_ops`.
- Dependencies: reuses many CN10K helpers (`cn10k_sqe_flush`, `cn10k_refill_pool_ptrs`, `cn10k_aura_freeptr`) plus generic mailbox and TC flow-list helpers from the rest of the NIC stack.
- Integration role: this file is the main silicon-variant override layer for CN20K. It changes interrupt topology, admin queue message types (`*_cn20k_aq_enq_req`), and TC MCAM allocation behavior.
- Risks: TC entry shifting only works when the earlier portion of the flow list uses the same MCAM keyword width (`kw_type`); mixed X2/X4 flows force allocation failure or special delete behavior. Reordering deletes and reinstalls entries incrementally, so a mid-sequence failure can leave software/hardware state diverged. IRQ teardown assumes the corresponding registration path populated `hw->pfvf_irq_devid`.
- Study notes: the CN20K pool init path creates page pools with fragment-aware sizing (`ALIGN(..., PAGE_SIZE)`), which differs from older silicon and matches the changed CN20K AQ formats.
