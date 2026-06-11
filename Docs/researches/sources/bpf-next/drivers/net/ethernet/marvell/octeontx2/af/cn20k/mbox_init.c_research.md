# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/mbox_init.c

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/mbox_init.c`
- Purpose: CN20K-specific mailbox interrupt handling, mailbox-memory allocation/programming, AF<->PF and PF<->VF interrupt enable/disable, and a CN20K-only helper for CINT/QINT context memory on non-OTX2/non-CN20K fallbacks.
- Important symbols/flow: interrupt handlers `cn20k_afvf_mbox_intr_handler` and `cn20k_mbox_pf_common_intr_handler`; registration helpers `cn20k_register_afvf_mbox_intr`/`cn20k_register_afpf_mbox_intr`; memory path `rvu_alloc_mbox_memory`, `cn20k_rvu_mbox_init`, `cn20k_free_mbox_memory`; enable/disable helpers for PF/VF interrupt masks.
- Dependencies/integration/risk: depends on RVU register accessors/macros, `qmem`, generic workqueue handlers (`rvu_queue_work`), IRQ naming arrays, and `ng_rvu->rvu_mbox_ops`. Risks: interrupt-vector bookkeeping is dense and hardware-specific; mailbox memory uses shared contiguous regions whose sizing and BAR aliasing must stay exact.
