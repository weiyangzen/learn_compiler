# Research: sources/bpf-next/drivers/media/usb/go7007/go7007-driver.c

Source group: `group-002254-f496231d44ea`
Grouped report: `Docs/researches/groups/group-002254-f496231d44ea_research.md`

## `sources/bpf-next/drivers/media/usb/go7007/go7007-driver.c`
- Purpose: core, bus-agnostic control path for `go7007`: firmware boot/reset, board-specific encoder init, I2C subdevice bring-up, stream start, and MPEG/MJPEG frame parsing with motion-detection event support.
- Important symbols: firmware path `go7007/go7007fw.bin`; boot/reset helpers `go7007_load_encoder()`, `go7007_boot_encoder()`, `go7007_reset_encoder()`; registration path `go7007_register_encoder()`; stream start `go7007_start_encoder()`; parser `go7007_parse_video_stream()` with `STATE_*` machine; motion helpers `go7007_motion_regions()` / `go7007_set_motion_regions()`.
- Dependencies/integration: relies on `go7007-priv.h`, HPI ops callbacks, onboard I2C init, V4L2 subdevices, ALSA init, firmware loading, and bus-specific code supplying `go7007_send_firmware()`, `go7007_stream_start()`, and interrupt transport.
- Risks/study notes: error handling is legacy-style and often returns plain `-1` instead of precise errno values. The parser is stateful across USB chunks and recognizes embedded timestamp/VBI/motion metadata, but VBI payload is effectively skipped here; if debugging capture corruption, study `go->state`, `frame_boundary()`, and how oversized frames are dropped.
