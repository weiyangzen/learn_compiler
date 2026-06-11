# Research: sources/bpf-next/drivers/media/usb/go7007/s2250-board.c

Source group: `group-002255-e4c96053ecee`
Grouped report: `Docs/researches/groups/group-002255-e4c96053ecee_research.md`

## `sources/bpf-next/drivers/media/usb/go7007/s2250-board.c`
- Purpose: board-specific V4L2 subdevice driver for Sensoray 2250/2251, implementing both video decoder and audio codec control directly over custom USB/I2C vendor transactions rather than reusing generic chip drivers.
- Important symbols: register tables `aud_regs`, `vid_regs`, `vid_regs_fp`, and `vid_regs_fp_pal`; helper accessors `write_reg()`, `write_reg_fp()`, and `read_reg_fp()`; private `struct s2250` state with subdev, controls, standard, input, and audio client.
- Integration role: binds as an I2C client named `"s2250"` on the GO7007 adapter, creates a dummy TLV320 audio client, and exposes subdev ops for `.s_std`, `.s_routing`, `.set_fmt`, audio routing, and control handling.
- Control/config behavior: brightness/contrast/saturation/hue map to VPX3226-like front-processor registers; `s2250_set_fmt()` toggles a scaler-related bit in register `0x12b` depending on height; audio input routing writes TLV320 register `0x08`.
- Dependencies: reaches through `i2c_get_adapdata()` to `struct go7007`, then down to `struct go7007_usb` and raw vendor requests `0x55/0x57/0x58/0x40/0x41`; this is tightly coupled to the USB transport layout duplicated from `go7007-usb.c`.
- Risks/study notes: the file duplicates `struct go7007_usb` and `go7007_usb_vendor_request()` knowledge instead of using a shared interface, so transport changes would easily desynchronize it. Error handling is mostly best-effort and several writes assume the vendor response echo is authoritative.
