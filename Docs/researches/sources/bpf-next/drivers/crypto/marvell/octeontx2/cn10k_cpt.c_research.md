# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/cn10k_cpt.c

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/cn10k_cpt.c`
- Purpose: CN10K-specific hardware operations, especially LMTST-based command submission and errata-related context handling.
- Important symbols: `cn10k_hw_ops` vs `otx2_hw_ops`, `cn10k_cpt_send_cmd`, `cn10k_cpt{pf,vf}_lmtst_init`, `cn10k_cpt_hw_ctx_{init,set,clear}`, `cn10k_cpt_ctx_flush`, `cptvf_hw_ops_get`.
- Dependencies: CN10K asm helpers, PF/VF/LF abstractions, common CPT ops interfaces, DMA allocation APIs.
- Integration role: swaps in CN10K-specific send/completion behavior when capability flags indicate LMTST support; also handles an AX errata path via synthetic HW context buffers.
- Risks: capability gating is central; wrong `cap_flag` selection changes submission mechanism entirely; errata helper sets bit 60 in `cptr_dma`, so callers must preserve that convention.
- Study notes: the performance-critical difference is LMTLINE copy plus `cn10k_lmt_flush()` instead of ordinary queue writes.
