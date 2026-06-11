# Research: sources/bpf-next/drivers/media/platform/atmel/atmel-isi.c

Source group: `group-002182-97a4394f1639`
Grouped report: `Docs/researches/groups/group-002182-97a4394f1639_research.md`

## `sources/bpf-next/drivers/media/platform/atmel/atmel-isi.c`
- Purpose: V4L2 capture driver for Atmel ISI, consuming frames from a camera subdevice over a parallel bus and DMA’ing them into vb2 buffers.
- Important symbols: `struct atmel_isi` holds MMIO, clocks, async notifier, current format, DMA descriptor pool, buffer queues, and V4L2 objects; `struct fbd` models HW frame-buffer descriptors; `struct isi_format` maps userspace fourcc to media-bus code, bytes-per-pixel, and swap configuration.
- Data path: `configure_geometry()` programs capture/preview sizing; `start_dma()` arms either codec or preview DMA path depending on format; `isi_interrupt()` handles reset/disable completions and transfer-done IRQs; `atmel_isi_handle_streaming()` completes the active buffer and advances to the next descriptor.
- Format negotiation: `isi_try_fmt()` and `isi_set_fmt()` translate between V4L2 pixel formats and subdev media-bus formats, using subdev `enum_frame_size`/`set_fmt`; `isi_formats_init()` filters the static format table down to what the bound sensor advertises.
- Integration role: probe registers a V4L2 device and video node, allocates coherent descriptor memory for `VIDEO_MAX_FRAME`, parses DT endpoint bus flags, wires an async notifier to the remote sensor, and uses runtime PM for the ISI clock.
- Risks/study notes: streaming depends on correct subdev behavior for `s_stream`, `enum_frame_size`, and format ops. Descriptor ownership is list-based and tightly coupled to vb2 buffer lifetime. Only limited parallel-bus widths are accepted in DT parse logic, and the visible `width_flags` field is initialized but not used within this file.
