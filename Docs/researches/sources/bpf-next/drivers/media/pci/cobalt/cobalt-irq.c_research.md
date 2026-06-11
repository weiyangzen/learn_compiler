# Research: sources/bpf-next/drivers/media/pci/cobalt/cobalt-irq.c

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-irq.c`
- Purpose: interrupt handler and deferred work for DMA completion and HDMI subdevice IRQs.
- Important symbols: `cobalt_dma_stream_queue_handler()` returns completed buffers and manages unstable-input/freewheel/CVI state transitions; `cobalt_irq_handler()` clears DMA/system interrupts, dispatches per-stream DMA completion, flags ADV IRQ work, tracks counters; `cobalt_irq_work_handler()` calls subdev ISR hooks and re-enables masks; `cobalt_irq_log_status()` reports/reset counters.
- Dependencies: BAR0 DMA status, BAR1 system IRQ mask/edge registers, VB2 buffer queues, generated register maps for CVI/video-measure/freewheel/clock-loss blocks.
- Integration role: critical runtime nexus between FPGA DMA, input lock monitoring, and userspace buffer completion.
- Risks: complex state machine for unstable frames and freewheel can drop or misclassify frames; direct `pr_err("no buffers!")` on IRQ path suggests unexpected queue starvation; mask/edge manipulation is subtle and hardware-coupled.
- Study notes: if studying capture reliability, start here plus `cobalt_start_streaming()` in V4L2 code.
