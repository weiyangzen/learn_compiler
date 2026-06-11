# Research: sources/bpf-next/drivers/media/usb/em28xx/em28xx-video.c

Source group: `group-002254-f496231d44ea`
Grouped report: `Docs/researches/groups/group-002254-f496231d44ea_research.md`

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-video.c`
- Purpose: main V4L2 analog/video/VBI/radio implementation for `em28xx`, including format negotiation, scaler/crop programming, URB parsing, vb2 queues, ioctls, media-controller entities, and device registration.
- Important symbols: format table `format[]`; resolution path `em28xx_set_outfmt()` / `em28xx_resolution_set()` / `em28xx_scaler_set()`; URB parsing `process_frame_data_em28xx()` and `process_frame_data_em25xx()`; streaming control `em28xx_start_analog_streaming()` / `em28xx_stop_streaming()` / `em28xx_stop_vbi_streaming()`; file lifecycle `em28xx_v4l2_open()` / `em28xx_v4l2_close()` / `em28xx_v4l2_init()`.
- Dependencies/integration: depends on `em28xx` core USB/I2C/audio helpers, subdevices via V4L2 async-style probing, VB2, media controller, tuner APIs, and the shared VBI queue ops from [em28xx-vbi.c](sources/bpf-next/drivers/media/usb/em28xx/em28xx-vbi.c). It is the analog counterpart to the DVB module.
- Risks/study notes: this file contains many hardware-specific “FIXME/not clear” comments and magic register scripts, especially for built-in `EM2828X` decoding. Visible correctness risks include ignoring the return value of `em28xx_set_alternate()`, taking a resource in `em28xx_start_analog_streaming()` before `em28xx_init_usb_xfer()` can fail, and using hardcoded `usb_set_interface(udev, 0, 0)` on close while most code uses `dev->ifnum`.
