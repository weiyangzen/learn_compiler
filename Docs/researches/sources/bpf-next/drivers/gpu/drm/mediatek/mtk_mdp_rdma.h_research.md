# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_mdp_rdma.h

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_mdp_rdma.h`
Purpose: configuration struct definition for MDP RDMA programming. Important symbols: `struct mtk_mdp_rdma_cfg` fields for pitch, base address, crop origin, dimensions, pixel format, and color encoding. Dependencies: consumers must pair it with the implementation functions in `mtk_mdp_rdma.c`. Integration role: simple ABI between higher-level plane/composer logic and RDMA hardware setup. Risks/study notes: only one plane address is represented, matching the implementation’s packed/single-plane assumptions.
