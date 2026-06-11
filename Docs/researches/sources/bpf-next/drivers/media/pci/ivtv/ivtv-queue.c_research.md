# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-queue.c

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-queue.c`
- Purpose: buffer queue utilities and stream buffer/SG allocation lifecycle.
- Important symbols: `ivtv_buf_copy_from_user`, `ivtv_buf_swap`, `ivtv_enqueue`, `ivtv_dequeue`, `ivtv_queue_move`, `ivtv_flush_queues`, `ivtv_stream_alloc`, `ivtv_stream_free`.
- Dependencies: per-stream spinlock, DMA mapping helpers, stream buffer sizing, and SG element types from core driver headers.
- Integration role: implements the free/full/io/predma/dma queue model that capture, playback, and IRQ code rely on.
- Risks: `ivtv_queue_move` has subtle behavior differences depending on source/destination and can steal whole DMA frames by `dma_xfer_cnt`; queue accounting correctness is critical for interrupt scheduling and userspace reads/writes.
- Study notes: understand `q_free`, `q_full`, `q_predma`, `q_dma`, and `q_io` before reading IRQ or file I/O paths.
