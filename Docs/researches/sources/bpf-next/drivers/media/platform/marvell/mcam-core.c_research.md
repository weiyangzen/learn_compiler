# Research: sources/bpf-next/drivers/media/platform/marvell/mcam-core.c

Source group: `group-002186-0a832528f715`
Grouped report: `Docs/researches/groups/group-002186-0a832528f715_research.md`

## `sources/bpf-next/drivers/media/platform/marvell/mcam-core.c`
- Purpose: shared Marvell camera core implementing format handling, vb2 integration, multiple DMA backends, sensor negotiation, streaming state machine, interrupts, and PM helpers.
- Important symbols: format table `mcam_formats[]`; buffer/state flags `CF_*`; DMA-mode-specific paths for vmalloc, DMA-contig, and DMA-SG; `struct mcam_vb_buffer`; controller setup functions `mcam_ctlr_*`; V4L2 ioctl/file ops; notifier callbacks `mccic_notify_*`; exported platform APIs `mccic_register/irq/shutdown/suspend/resume`.
- Dependencies: V4L2 subdev/notifier/control APIs, vb2 vmalloc/contig/sg allocators, runtime PM, generic clocks, and platform callbacks supplied through `struct mcam_camera`.
- Integration role: central reusable engine behind both `cafe-driver` and `mmp-driver`, abstracting hardware generation differences mostly through buffer mode and platform hooks.
- Risks: code paths are heavily stateful and lock-sensitive, especially SG restart handling (`CF_SG_RESTART`) and mixed interrupt/workqueue delivery. Module params can materially alter behavior (`buffer_mode`, `alloc_bufs_at_read`, `n_dma_bufs`, `flip`), so reproducing bugs requires noting runtime settings.
- Study notes: the most important architectural split is by buffer mode. VMALLOC uses internal coherent DMA buffers and memcpy to userspace buffers; contig and SG map user buffers directly. That choice changes both performance and interrupt semantics.
