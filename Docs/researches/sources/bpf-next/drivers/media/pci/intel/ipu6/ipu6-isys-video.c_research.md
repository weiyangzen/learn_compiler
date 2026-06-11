# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-video.c

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-video.c`
- Purpose: top-level V4L2 video-node implementation for ISYS capture, spanning format negotiation, media-link validation, firmware stream open/start/stop/close, stream allocation, and runtime watermark calculation.
- Key symbols/config: `ipu6_isys_pfmts[]` is the driver’s visible pixel/meta format table mapping V4L2 formats to media-bus codes and firmware frame formats; `ipu6_isys_try_fmt_cap()` aligns stride to 64 bytes and inflates `sizeimage` for DMA overshoot; `ipu6_isys_video_set_streaming()` is the central bridge between media-subdevice stream enablement and firmware commands.
- Dependencies/integration/risks: depends on queue code, CSI-2 helpers, power-managed firmware transport, and routing state from subdevices; stream ownership is shared across multiple video devices via `ipu6_isys_stream`, so `nr_queues/nr_streaming` bookkeeping is critical; watermark/IWAKE math can disable power optimizations if sensor controls do not expose reliable pixel rate or hblank.
