# Research: sources/bpf-next/drivers/crypto/caam/sg_sw_qm.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/caam/sg_sw_qm.h`
- Purpose: converts Linux `scatterlist` segments into legacy QMan `qm_sg_entry` format for CAAM/QMan integration.
- Important symbols/config: `__dma_to_qm_sg`, `dma_to_qm_sg_one{,_last,_ext,_last_ext}`, `sg_to_qm_sg`, and `sg_to_qm_sg_last`; offsets are masked with `QM_SG_OFF_MASK`, lengths/final bits are written with QMan helpers.
- Dependencies/integration/risk: depends on `<soc/fsl/qman.h>` and pre-mapped DMA scatterlists. Risks are implicit assumptions that `sg` has enough mapped entries for `len`, and that callers understand `sg_to_qm_sg()` intentionally does not set the final bit.
