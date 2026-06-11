# Research: sources/bpf-next/drivers/media/pci/tw5864/tw5864-core.c

Source group: `group-002176-c2606fb14a47`
Grouped report: `Docs/researches/groups/group-002176-c2606fb14a47_research.md`

## `sources/bpf-next/drivers/media/pci/tw5864/tw5864-core.c`
- Purpose: PCI probe/remove and top-level interrupt handling for TW5864 multimedia capture/encoder hardware.
- Important symbols/config: `DRIVER_NAME`, `video_nr[]` module param, PCI ID table, `tw5864_irqmask_apply`, IRQ handler `tw5864_isr`, sub-ISRs `tw5864_h264_isr` and `tw5864_timer_isr`, probe/remove (`tw5864_initdev`, `tw5864_finidev`).
- Dependencies: V4L2 device registration, PCI managed resource helpers (`pcim_*`, `devm_request_irq`), MMIO helpers/macros from `tw5864.h`, and video subsystem init/fini from `tw5864-video.c`.
- Integration role: sets up MMIO and IRQs, reports hardware/H.264 core revisions, delegates per-frame processing to the video module, and advances the single hardware encoder across inputs in round-robin fashion.
- Risks: unknown interrupt bits are only logged after clearing all interrupt status; H.264 ring overflow drops frames with an error; timer ISR silently returns if encoder is busy, so starvation/debugging depends on external timing and state.
- Study notes: the hardware has one encoder engine shared across inputs. Timer IRQ polls for fresh raw frames per channel; VLC-done IRQ finalizes encoded output and re-arms DMA addresses for the next output buffers.
