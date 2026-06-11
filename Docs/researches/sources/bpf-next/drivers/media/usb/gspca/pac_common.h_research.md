# Research: sources/bpf-next/drivers/media/usb/gspca/pac_common.h

Source group: `group-002259-229523851956`
Grouped report: `Docs/researches/groups/group-002259-229523851956_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/pac_common.h`
Purpose: shared PAC-family helper header, currently providing autogain timing constant and a streaming SOF marker parser.

- `PAC_AUTOGAIN_IGNORE_FRAMES` documents a cross-driver timing rule: settings take effect at least one frame later, so autogain must skip subsequent frames after an adjustment.
- `pac_sof_marker[5]` defines the fixed start-of-frame signature `ff ff 00 ff 96`.
- `pac_find_sof()` implements a 5-state byte-stream matcher that can span packet boundaries using caller-owned `*sof_read`.
- Dependency surface is minimal: it needs `struct gspca_dev`, uses `gspca_dbg(..., D_FRAM, ...)`, and returns a pointer into the caller’s packet buffer.
- Integration role: intended for PAC207/PAC73xx-family drivers such as `pac7311.c`, which keep parser state in device-private storage and call it during packet scan.
- Risks/study notes: header-only static function means each including C file gets a private copy. The matcher is tolerant of repeated `0xff` bytes, which is important for false-start recovery in compressed streams.
