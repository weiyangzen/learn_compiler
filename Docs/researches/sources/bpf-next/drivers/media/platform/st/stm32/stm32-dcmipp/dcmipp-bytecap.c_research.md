# Research: sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-bytecap.c

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-bytecap.c`
- Purpose: capture-end video node for the DCMIPP topology. It consumes media-bus frames from upstream DCMIPP entities and exposes a vb2/V4L2 capture interface.
- Important symbols: `dcmipp_bytecap_pix_map_list[]` maps mbus codes to userspace pixel formats. `struct dcmipp_bytecap_device` tracks queue state, active/next buffers, counters, source subdev caching, and MMIO base. `dcmipp_bytecap_start_streaming`, `dcmipp_bytecap_set_next_frame_or_stop`, and IRQ handlers implement double-buffered capture scheduling.
- Dependencies: DCMIPP common helpers/macros, media controller, vb2 DMA-contig, runtime PM, and upstream subdev stream enable/disable.
- Integration role: terminal node in the DCMIPP graph. It validates link format compatibility, manages capture buffer addresses/limits in hardware, and translates frame/vsync/overrun interrupts into buffer lifecycle events.
- Risks: active/next buffer sequencing is subtle and depends on DCMIPP shadow-register behavior at VSYNC. Overrun/frame ordering can leave buffers recycled in unusual ways. `min_queued_buffers = 1` is technically enough for vb2, but the logic often expects a second buffer for smooth restart. JPEG size handling is just `width * height`.
- Study notes: the key design is the hardware-driven active/next swap on VSYNC; read `dcmipp_bytecap_irq_thread()` together with `dcmipp_bytecap_set_next_frame_or_stop()`.
