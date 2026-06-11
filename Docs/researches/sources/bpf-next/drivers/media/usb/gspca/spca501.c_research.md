# Research: sources/bpf-next/drivers/media/usb/gspca/spca501.c

Source group: `group-002260-e200151ae9d9`
Grouped report: `Docs/researches/groups/group-002260-e200151ae9d9_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/spca501.c`
This is a raw-format SPCA501 driver, not JPEG-based. `struct sd` caches user control values plus a subtype enum, though most cached fields are not actively used outside subtype selection. The advertised pixel format is `V4L2_PIX_FMT_SPCA501` with 160x120, 320x240, and 640x480 modes.

Most of the file is large register vectors for different camera families: generic SPCA501 defaults/open data, 3Com-specific startup, Arowana/SPCA501C startup, and an “unknown Ori” camera path. `write_vector` applies these tables via `reg_write`. Runtime control is straightforward: `sd_init` chooses an init vector by subtype, `sd_start` pushes an open vector then enables the ISO engine and resolution-specific mode bits, `sd_stopN` disables streaming, and `sd_pkt_scan` splits frames using the first byte of each packet and the fixed `SPCA501_OFFSET_DATA`.

Dependencies are only GSPCA and USB/V4L2 core APIs; there is no JPEG helper layer. Control registration exposes brightness, contrast, saturation, blue balance, and red balance, with setters writing directly to CCDSP or TG registers.

Risks and study notes: the init/open tables are very large, duplicated, and sparsely explained. `sd_init`/`sd_start` use subtype-specific vectors that are difficult to validate without hardware traces. `device_table` includes a placeholder `0x0000:0x0000` device. `struct sd` stores `contrast`, `brightness`, and balance fields, but the visible code mostly writes controls directly rather than using those caches.
