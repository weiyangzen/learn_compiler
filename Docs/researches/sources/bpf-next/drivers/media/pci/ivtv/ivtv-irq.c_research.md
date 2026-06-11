# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-irq.c

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-irq.c`
- Purpose: interrupt handler and deferred work path for encoder/decoder DMA, PIO fallback, PCM forwarding, VBI reinsertion, YUV vsync-driven updates, and DMA timeout recovery.
- Important symbols: `ivtv_irq_handler`, `ivtv_irq_work_handler`, `stream_enc_dma_append`, `dma_post`, `ivtv_dma_stream_dec_prepare`, `ivtv_irq_dma_read`, `ivtv_irq_enc_dma_complete`, `ivtv_irq_dma_err`, `ivtv_irq_dec_data_req`, `ivtv_irq_vsync`, `ivtv_unfinished_dma`.
- Dependencies: queue primitives, mailbox register fetches, VBI and YUV processors, UDMA support, waitqueues, timers, and low-level register/memory access macros.
- Integration role: converts firmware/hardware interrupts into queue transitions, wakeups, V4L2 events, and subsequent DMA scheduling. It is the core runtime data pump for both capture and playback.
- Risks: dense state-machine logic with multiple flag domains (`i_flags`, `s_flags`), retry loops, direct register pokes, magic cookie resynchronization, and mixed DMA/PIO handling. Correctness depends on ordering under `dma_reg_lock` and on firmware mailbox contents matching expectations.
- Study notes: the encoder path builds SG lists from device offsets; decoder path schedules host-to-device transfers; vsync also drives YUV page flips and VBI passthrough updates, so it is more than a display event.
