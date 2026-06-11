# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-streams.c

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-streams.c`
- Purpose: owns cx18 stream object setup, V4L2/vb2 registration, stream start/stop, firmware task creation, MDL queue loading, and VBI/YUV special configuration.
- Important symbols: `cx18_stream_info[]` maps stream types to name/device caps/DMA mode; vb2 callbacks `cx18_queue_setup`, `cx18_buf_prepare`, `cx18_start_streaming`, `cx18_stop_streaming`; `cx18_stream_init()` initializes queues/work/timers and YUV vb2 queue; `cx18_start_v4l2_encode_stream()` creates firmware tasks, configures channel type/encoder params, sets MDL ACK pointers, and starts capture; `cx18_stop_v4l2_encode_stream()` releases MDLs and destroys the task.
- Dependencies: V4L2/vb2 core, cx18 mailbox/API helpers, queue helpers, SCB layout, DVB registration, subdev VBI routing, and cx2341x control handler setup.
- Integration role: this is the orchestration layer between user-facing devices and low-level queue/firmware mechanics. Queue code provides descriptors; SCB provides shared memory; stream code decides when and how each stream is exposed and activated.
- Risks: start/stop sequencing is state-heavy and spread across bitflags, atomics, timers, and firmware calls; TS capture is treated specially and skips much of the analog setup; several behaviors depend on firmware quirks documented only in comments, such as VBI line counts and VFC mode toggling.
- Study notes: follow `cx18_streams_setup()`/`cx18_streams_register()` for device lifetime, then `cx18_start_v4l2_encode_stream()` for runtime behavior. The YUV path is distinct because it uses vb2 streaming buffers instead of only the MDL read path.
