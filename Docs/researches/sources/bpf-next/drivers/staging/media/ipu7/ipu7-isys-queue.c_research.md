# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-queue.c

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-queue.c`
- Purpose: videobuf2 queue implementation and firmware buffer submission logic for capture queues.
- Important symbols: `ipu7_isys_buf_init/cleanup()` map and unmap SG tables for DMA; `buffer_list_get()` aggregates one buffer from each queue in a shared stream; `ipu7_isys_buffer_to_fw_frame_buff()` fills the firmware `ipu7_insys_buffset`; `ipu7_isys_queue_buf_ready()` matches firmware completion back to active buffers by DMA address.
- Dependencies: vb2/vb2-dma-sg, ISYS firmware ABI headers, DMA helpers, stream/video types, and timestamp/sequence tracking from `ipu7_isys_stream`.
- Integration role: this file is the queue-to-firmware bridge. It turns user buffers into firmware capture requests, handles stream start sequencing, and returns buffers with `DONE` or `ERROR`.
- Risks: buffer matching is address-based, so duplicate/reused DMA addresses would be problematic; active/incoming list manipulation spans spinlocks and mutexes and depends on strict ordering; `start_streaming()` warns if no initial buffer list exists, implying queue coordination is fragile.
- Study notes: firmware stream start is lazy. First fully-populated queue set triggers `ipu7_isys_stream_start()`, later buffers use plain capture commands; timestamps are reconstructed from SOF TSC data rather than completion arrival time.
