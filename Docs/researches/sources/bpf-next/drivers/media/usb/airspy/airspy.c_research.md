# Research: sources/bpf-next/drivers/media/usb/airspy/airspy.c

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/airspy/airspy.c`
- Purpose: full USB/V4L2 SDR driver for AirSpy. It exposes one SDR capture node, manages control transfers for tuning/gain, and streams bulk USB samples into `vb2` buffers.
- Important symbols: `struct airspy` is the central device state; `airspy_ctrl_msg()` is the firmware command gateway; `airspy_urb_complete()` handles bulk sample ingestion; `airspy_vb2_ops`, `airspy_ioctl_ops`, and `airspy_ctrl_ops` bind the device into V4L2/videobuf2/control frameworks. Supported sample format is only `V4L2_SDR_FMT_RU12LE`, backed by `BULK_BUFFER_SIZE`.
- Dependencies/integration: depends on USB core, V4L2 SDR APIs, vb2, and control/event helpers. Probe registers a `v4l2_device`, control handler, queue, and `video_device`; disconnect unregisters them and drops the USB handle.
- Risks: `airspy_ctrl_msg()` only whitelists a narrow command subset, so new firmware commands require explicit switch updates. Streaming is built around fixed-size coherent buffers and a single pixel format, so format/rate extensibility is limited. Control commands for gain/AGC are encoded through USB control direction/value/index conventions that are easy to break if modified without protocol docs.
- Study notes: the lock ordering comment matters: `v4l2_lock` before `vb_queue_lock`. Stream lifetime is `start_streaming()` -> alloc coherent buffers -> alloc/submit URBs -> `CMD_RECEIVER_MODE=1`; stop tears this down in reverse and marks queued buffers error.
