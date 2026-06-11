# Research: sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-stats.c

Source group: `group-002179-dc943e173624`
Grouped report: `Docs/researches/groups/group-002179-dc943e173624_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-stats.c`
- Purpose: Metadata-capture video node for AF/AWB/AE statistics. It prepares DMA destinations, exposes a V4L2 meta capture queue, and completes buffers from the frame-end ISR.
- Important symbols/config: `c3_isp_stats_pre_cfg()` configures AF stat source selection, AE luma mode, and DMA sizes in 16-byte units. `c3_isp_stats_cfg_dmawr_addr()` lays out AWB, AE, and AF stats structures sequentially inside one userspace buffer. `c3_isp_stats_isr()` completes the current buffer and rotates to the next pending one.
- Dependencies/integration: Requires contiguous DMA buffers via `vb2_dma_contig_memops`; the hardware writes directly into userspace-backed capture memory. Integrates with `c3_isp_irq_handler()` and uses struct sizes from `linux/media/amlogic/c3-isp-config.h`.
- Risks/study notes: Buffer layout is fixed by struct sizes, so any ABI mismatch in userspace/kernel headers would corrupt interpretation. `min_queued_buffers = 2` suggests one active DMA target plus one queued replacement; starvation will leave `stats->buff` null and stats DMA unprepared. Unlike params, no content validation exists because hardware is producing the payload.
