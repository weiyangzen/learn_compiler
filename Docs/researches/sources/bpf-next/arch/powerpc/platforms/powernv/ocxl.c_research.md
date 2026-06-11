# Research: sources/bpf-next/arch/powerpc/platforms/powernv/ocxl.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/ocxl.c`
- Purpose: PowerNV OpenCAPI support for actag allocation, PASID limits, transport-layer capability/configuration, translation MMIO register mapping, SPA setup, LPAR mapping, and TLB invalidation.
- Important symbols/config: `pnv_ocxl_fixup_actag()` PCI fixup, `pnv_ocxl_get_actag()`, `pnv_ocxl_get_pasid_count()`, `pnv_ocxl_get_tl_cap()/set_tl_conf()`, `pnv_ocxl_map_xsl_regs()`, `pnv_ocxl_spa_setup()`, `pnv_ocxl_map_lpar()`, `pnv_ocxl_tlb_invalidate()`.
- Dependencies/integration: depends on PCI DVSEC parsing, PowerNV PHB type `PNV_PHB_NPU_OCAPI`, OPAL NPU calls, OF properties (`ibm,opal-xsl-*`, `ibm,mmio-atsd`), and a global mutex-protected per-link accounting list.
- Risks/study notes: actag assignment is proportional and deferred until first consumer query, so correctness depends on the enumeration-time fixup having run for all functions; several limits are hardcoded to P9 assumptions (`64` actags, `15` PASID bits, TL capability table). The fixup/allocation relationship is the main integration detail to understand.
