# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-queue.c

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-queue.c`
- Purpose: videobuf2 queue implementation for IPU6 ISYS capture queues, covering DMA mapping, buffer lifecycle, stream start/stop, firmware submission, and completion back to userspace.
- Key symbols/config: `ipu6_isys_buf_init/cleanup()` map SG tables and cache `dma_addr`; `buffer_list_get()` aggregates one buffer per queue into a firmware frame set; `ipu6_isys_stream_start()` and `buf_queue()` push `IPU6_FW_ISYS_SEND_TYPE_STREAM_CAPTURE` work; `start_streaming()/stop_streaming()` coordinate media-pipeline setup, firmware open/close, queue registration, and watermark updates.
- Dependencies/integration/risks: tightly coupled to `ipu6-isys-video.*`, firmware ABI structs, vb2, V4L2 media routing, and stream state in `struct ipu6_isys_stream`; locking is split across queue spinlocks, `stream->mutex`, and global `stream_mutex`, so ordering is important; recovery paths mark `need_reset` if active buffers remain, indicating FW/HW desynchronization is expected failure handling.
