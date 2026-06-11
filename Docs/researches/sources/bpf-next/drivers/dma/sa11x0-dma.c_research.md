# Research: sources/bpf-next/drivers/dma/sa11x0-dma.c

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/sa11x0-dma.c`
- Purpose: SA11x0 DMAEngine slave/cyclic driver that multiplexes many virtual channels onto six physical DMA channels with double-buffer hardware.
- Important symbols/configuration: SA11x0 register/bit definitions (`DCSR_*`, `DDAR_*`), physical/virtual channel structs, SG-based descriptor `sa11x0_dma_desc`, static channel descriptions mapping string names to DDAR encodings.
- Dependencies: `virt-dma`, platform IRQ/MMIO resources, system sleep PM hooks.
- Integration role: virtual channels are created per peripheral endpoint; pending vchans are assigned to free physical channels by a tasklet; IRQs advance buffer A/B completions, optionally chain compatible descriptors, and deliver cyclic period callbacks. Driver exposes both slave SG and cyclic prep paths plus a filter map for named client requests.
- Risks: scheduling and ownership are heavily split between per-channel lock and device lock; suspend/resume snapshots raw DMA buffer registers and assumes in-flight descriptors remain coherent across sleep; residue calculation is best-effort based on current DMA address scanning SG segments.
- Study notes: hardware only supports native transfer direction per endpoint, enforced from `DDAR_RW`; large SG entries are internally split to respect `DMA_MAX_SIZE` while preserving alignment.
