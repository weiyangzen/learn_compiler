# Research: sources/bpf-next/drivers/dma/k3dma.c

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/k3dma.c`
- Purpose: HiSilicon K3 DMA engine driver supporting memcpy, slave SG, and cyclic transfers using `virt-dma` over dynamically assigned physical channels.
- Important symbols/configuration: hardware register offsets `CX_*`/`INT_*`; software structures `k3_dma_dev`, `k3_dma_phy`, `k3_dma_chan`, `k3_dma_desc_sw`; scheduler/tasklet path `k3_dma_tasklet`; prep paths `k3_dma_prep_memcpy`, `k3_dma_prep_slave_sg`, `k3_dma_prep_dma_cyclic`.
- Dependencies/integration/risk/study notes: depends on DT properties (`dma-channels`, `dma-requests`, `dma-channel-mask`), clocks, platform IRQs, and `virt-dma`; integrates a virtual-channel queue onto a smaller pool of physical channels; risk centers on channel assignment races, residue reconstruction from current LLI/count registers, and pause/resume semantics when a virtual channel has not yet been bound.
