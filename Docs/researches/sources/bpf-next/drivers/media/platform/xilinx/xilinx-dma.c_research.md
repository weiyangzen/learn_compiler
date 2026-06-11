# Research: sources/bpf-next/drivers/media/platform/xilinx/xilinx-dma.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-dma.c`
- Purpose: DMA-backed V4L2 video node implementation for Xilinx video pipelines, bridging media graph subdevices to vb2 capture/output queues and DMAengine interleaved transfers.
- Important symbols/deps: `xvip_pipeline_*` for shared pipeline validation/stream counting, `xvip_dma_buffer`, vb2 ops (`queue_setup`, `buf_queue`, `start/stop_streaming`), ioctl ops, format helpers `__xvip_dma_try_format()` and `xvip_dma_verify_format()`, `dmaengine_prep_interleaved_dma()`. Depends on `xilinx-dma.h`, `xilinx-vip.h`, `xilinx-vipp.h`, V4L2/vb2, and DMAengine.
- Integration/risk/study notes: capture/output nodes share a pipeline-wide stream counter so the graph only starts when all DMA endpoints are ready; format is validated against the remote subdev before streaming. Risks include strict format equality checks causing `-EINVAL`, no explicit rollback if `xvip_pipeline_set_stream(pipe, true)` were ever to fail because its return is ignored, and buffer completion assumes a single-plane contiguous payload sized by current format.
