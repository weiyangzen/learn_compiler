# Research: sources/bpf-next/drivers/crypto/caam/sg_sw_qm2.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/caam/sg_sw_qm2.h`
- Purpose: DPAA2 variant of the QMan scatter-gather conversion helpers.
- Important symbols/config: `dma_to_qm_sg_one`, `sg_to_qm_sg`, `sg_to_qm_sg_last`; uses `dpaa2_sg_set_*` helpers to populate address, format, length, BPID, offset, and final flag.
- Dependencies/integration/risk: depends on `<soc/fsl/dpaa2-fd.h>` and DMA-mapped scatterlists. Semantics mirror `sg_sw_qm.h`, so study both together when tracing CAAM support across DPAA generations.
