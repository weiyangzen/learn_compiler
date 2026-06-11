# Research: sources/bpf-next/drivers/media/usb/hdpvr/hdpvr-video.c

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/hdpvr/hdpvr-video.c`
**Purpose:** User-facing V4L2 video interface and streaming engine for HD PVR, using bulk URBs, a worker thread, waitqueues, and read/poll-based capture. **Key symbols/config:** `struct hdpvr_fh`, `hdpvr_alloc_buffers()`, `hdpvr_submit_buffers()`, `hdpvr_start_streaming()`, `hdpvr_stop_streaming()`, `hdpvr_read()`, V4L2 ioctls for standards, DV timings, inputs, audio, and MPEG controls. **Deps/integration:** consumes control helpers from `hdpvr-control.c`; registers controls in `hdpvr_register_videodev()` and owns `video_device` release cleanup. **Risks:** timeout recovery in `hdpvr_read()` forcibly restarts the stream with a fixed 4-second delay; the legacy-vs-DV-timings compatibility mode is per-filehandle and easy to misread. **Study notes:** this driver does not use vb2 for capture; it manages its own URB/buffer lists and exposes a read-oriented MPEG device.
