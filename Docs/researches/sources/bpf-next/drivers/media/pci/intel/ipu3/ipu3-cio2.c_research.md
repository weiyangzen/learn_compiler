# Research: sources/bpf-next/drivers/media/pci/intel/ipu3/ipu3-cio2.c

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu3/ipu3-cio2.c`
- Purpose: full Intel IPU3 CIO2 PCI capture driver, spanning DMA/FBPT programming, CSI-2 receiver setup, VB2 buffer lifecycle, V4L2 video/subdev exposure, async sensor binding, and PCI/PM entry points.
- Important symbols: `formats[]` maps media-bus codes to CIO2 fourcc/MIPI type; `cio2_find_format()` and `cio2_bytesperline()` normalize format state; FBPT helpers (`cio2_fbpt_*`) build DMA-visible frame buffer pointer tables with dummy pages/LOPs as a safety net; `cio2_hw_init()`/`cio2_hw_exit()` program register blocks and DMA channel 0.
- Dependencies: Linux PCI/DMA/runtime-PM APIs, media controller/V4L2/videobuf2, fwnode parsing, and `ipu_bridge_*` helpers for firmware graph or SSDB-derived sensor topology.
- Integration role: bridges remote camera sensor subdevs to one CIO2 queue per CSI2 port, exposes `/dev/videoX` plus `/dev/v4l-subdevX`, validates sink/source format agreement, and converts completed DMA frames into VB2 completion plus `V4L2_EVENT_FRAME_SYNC`.
- Risks: heavy hardware coupling through magic constants and register writes; queueing relies on local IRQ disable to avoid FBPT starvation; `cio2_buffer_done()` trusts DMA-updated FBPT state; suspend/resume rearranges circular FBPT entries and can halt capture if validity bits or ordering are wrong.
- Study notes: trace `cio2_vb2_start_streaming()` → `cio2_hw_init()` → `v4l2_subdev_call(..., s_stream, 1)` for bring-up; trace `cio2_irq()`/`cio2_irq_handle_once()` for completion and error paths; note the separation between subdev mbus format and video-node pixel format.
