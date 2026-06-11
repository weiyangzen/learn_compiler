# Research: sources/bpf-next/drivers/media/pci/cobalt/cobalt-v4l2.c

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-v4l2.c`
- Purpose: main V4L2/VB2 userspace interface for Cobalt video and audio-associated streams.
- Important symbols: VB2 ops (`cobalt_queue_setup`, `cobalt_buf_init`, `cobalt_buf_queue`, `cobalt_start_streaming`, `cobalt_stop_streaming`); input/output hardware programming in `cobalt_enable_input()`/`cobalt_enable_output()`; extensive ioctl handlers for timings, format, EDID, input/output selection, status logging; `cobalt_node_register()` wires each stream into V4L2 or ALSA.
- Dependencies: VB2 DMA-SG, V4L2 subdev APIs, generated register maps, DMA descriptor helpers, CPLD clock setter, ALSA bridge.
- Integration role: user-visible face of the Cobalt driver, owning format negotiation, stream lifecycle, DMA queueing, and node registration.
- Risks: many pathways assume fixed HDMI/generator timing models; audio streams reuse VB2 queue objects but are not registered as V4L2 devices, which makes stream semantics non-obvious; start/stop paths manipulate several FPGA blocks and depend on interrupt-driven state recovery.
- Study notes: `cobalt_node_register()` reveals the stream taxonomy: video nodes for non-audio streams, ALSA devices for audio streams, dummy nodes when subdevices are absent.
