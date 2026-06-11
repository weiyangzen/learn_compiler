# Research: sources/bpf-next/drivers/media/pci/cx88/cx88-video.c

Source group: `group-002163-4840cc842886`
Grouped report: `Docs/researches/groups/group-002163-4840cc842886_research.md`

## `sources/bpf-next/drivers/media/pci/cx88/cx88-video.c`
Purpose: main cx8800 V4L2 driver for analog video capture, VBI, radio, controls, IRQ handling, device registration, and board-level mux/audio routing.

Important symbols/configuration: module params `video_nr[]`, `vbi_nr[]`, `radio_nr[]`, `video_debug`, `irq_debug`; format table `formats[]`; control metadata `cx8800_vid_ctls[]` and `cx8800_aud_ctls[]`; mux/audio router `cx88_video_mux()`; DMA/vb2 path `start_video_dma()`, `buffer_prepare()`, `buffer_queue()`, `cx8800_video_qops`; ioctl handlers for format, input, tuner, frequency; IRQ path `cx8800_vid_irq()` / `cx8800_irq()`; device lifecycle `cx8800_initdev()` / `cx8800_finidev()`.

Dependencies: cx88 core/audio/VBI helpers, V4L2/vb2, PCI IRQ/DMA, tuner and subdev calls, optional WM8775 and tvaudio I2C subdevices.

Integration role: this is the analog-facing frontend. It owns PCI function 0, sets default norm/input, exposes video/vbi/radio nodes, coordinates tuner frequency and audio standard changes, and shares `core` state with cx88-mpeg for hybrid cards.

Risks: several hardcoded assumptions remain, e.g. `cx88_enum_input()` limits to first four inputs despite board structs allowing more; streaming start assumes at least one queued buffer; board-specific subdevice loading/probing is scattered through init; suspend/resume only partially reinitializes hardware.

Study notes: `cx88_video_mux()` is central for board bring-up because it touches GPIO, input format bits, filters, and external audio routing. Audio and video control handlers both may mirror settings into external WM8775 hardware.
