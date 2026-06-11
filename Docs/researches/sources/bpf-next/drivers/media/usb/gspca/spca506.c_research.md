# Research: sources/bpf-next/drivers/media/usb/gspca/spca506.c

Source group: `group-002260-e200151ae9d9`
Grouped report: `Docs/researches/groups/group-002260-e200151ae9d9_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/spca506.c`
This driver is different from the webcam-only files: it drives an SPCA506 bridge connected to a Philips SAA7113 video decoder, so it behaves more like an analog video grabber. `struct sd` caches `norme` and `channel`, and supported modes reuse `V4L2_PIX_FMT_SPCA505` resolutions.

Key functionality is the bridge-side I2C shim (`spca506_Initi2c`, `spca506_WriteI2c`) and the analog-input selection logic (`spca506_SetNormeInput`, `spca506_GetNormeInput`). `sd_init` and `sd_start` are long sequences of raw register writes and SAA7113 programming; `spca506_Setsize` configures output geometry and compression-related registers. Controls map directly to SAA7113 brightness/contrast/saturation/hue registers and then poke register `0x09` to latch/apply the setting.

Integration is again via `sd_desc` and standard GSPCA probe/start/stop/pkt_scan hooks. The packet parser is the usual SPCA raw framing pattern: first byte indicates start/drop/continuation, with a 10-byte header skip on frame starts.

Risks and study notes: there is almost no error handling in the USB/I2C helpers. `struct sd` stores `norme` and `channel` as `char`, but the setter/getter API uses V4L2 standard bitmasks and wider integer types, so cached standards may be truncated. The init/start sequences are duplicated and dense with unexplained constants. Channel validation is partial and explicitly marked `fixme`.
