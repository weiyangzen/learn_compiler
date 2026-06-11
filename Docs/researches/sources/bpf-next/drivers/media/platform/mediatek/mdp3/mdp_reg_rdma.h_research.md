# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_rdma.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_rdma.h`
- Purpose: RDMA register map and masks for MDP3, including source base/end/offset, geometry, transform, and DMABUF/ultra-threshold registers.
- Important symbols: `MDP_RDMA_*` offsets, especially `SRC_BASE_*`, `SRC_END_*`, `SRC_OFFSET_*`, `MF_*`, `TRANSFORM_0`, and DMABUF threshold registers.
- Dependencies: RDMA component ops and SoC capability flags.
- Integration role: one of the main DMA ingress engines in the pipeline.
- Risks: large surface with many SoC-conditional fields; some masks differ subtly from what callers use.
- Study notes: UFO/10-bit support is visible via dedicated decode-length base registers.
