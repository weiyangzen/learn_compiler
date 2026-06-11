# Research: sources/bpf-next/drivers/media/usb/pwc/pwc.h

Source group: `group-002268-cdcea3e6eaa5`
Grouped report: `Docs/researches/groups/group-002268-cdcea3e6eaa5_research.md`

## `sources/bpf-next/drivers/media/usb/pwc/pwc.h`
- Purpose: central shared header for the Philips `pwc` USB webcam driver; defines protocol constants, camera capability bits, frame/buffer structures, per-device state, debug/logging macros, and cross-file function declarations.
- Important symbols: `PWC_VERSION`, codec selection macros (`DEVICE_USE_CODEC1/2/3`), USB transfer sizing (`MAX_ISO_BUFS`, `ISO_FRAMES_PER_DESC`, `ISO_BUFFER_SIZE`), decompressed frame cap `PWC_FRAME_SIZE`, control selector constants for luminance/chrominance/status/pan-tilt, and size enum `PSZ_*`.
- Core state: `struct pwc_device` owns V4L2 registration (`video_device`, `v4l2_device`), `vb2_queue`, queued buffer list plus lock ordering (`vb_queue_lock` before `v4l2_lock`), USB URBs, active fill buffer, image geometry, decompressor-private union (`dec1` vs `dec23`), and clustered V4L2 controls with cached sensor values.
- Dependencies/integration: ties the driver to USB, V4L2/vb2, optional evdev input, and external decompressor headers `pwc-dec1.h` / `pwc-dec23.h`; exports APIs expected from `pwc-misc.c`, `pwc-ctrl.c`, and `pwc-uncompress.c`.
- Risks/study notes: correctness depends heavily on lock ordering and the unplug rule that `udev` is set only with both mutexes held; control caching uses jiffies and can go stale if invalidation is mishandled elsewhere; the packed on-wire `pwc_raw_frame` layout and header/trailer sizes are ABI-relevant for decompression.
