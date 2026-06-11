# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_reqmgr.h

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_reqmgr.h`
Purpose: request-manager data model plus inline SG/DMA preparation helpers. It defines software request structures, pending queue entries, command words, and the buffer packing routines used before handing work to hardware.

Important symbols/configuration: request limits (`OTX2_CPT_MAX_SG_*`, `OTX2_CPT_MAX_REQ_SIZE`), DMA mode flags, `struct otx2_cpt_req_info`, `struct otx2_cpt_inst_info`, SG component structs for legacy and CN10K SGv2, and the constructors `otx2_sg_info_create()` / `cn10k_sgv2_info_create()`.

Dependencies: `otx2_cpt_common.h`, DMA mapping APIs, `union otx2_cpt_res_s` from hw types, and request manager users in VF datapath code.

Integration role: this header bridges high-level crypto requests to the low-level instruction format by building gather/scatter lists, mapping DMA, and allocating the result buffer with hardware-required alignment.

Risks: inline helpers do substantial work inside headers; cleanup must match partially-mapped state precisely; SGv1 uses big-endian length/pointer fields while SGv2 writes host-endian fields; alignment math is nontrivial and easy to break.

Study notes: compare `setup_sgio_components()` vs `sgv2io_components_setup()` and the different memory layouts of `otx2_sg_info_create()` vs `cn10k_sgv2_info_create()`; those differences explain later capability-based dispatch in VF probe.
