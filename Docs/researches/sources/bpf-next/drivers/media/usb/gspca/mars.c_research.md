# Research: sources/bpf-next/drivers/media/usb/gspca/mars.c

Source group: `group-002257-da1928088e36`
Grouped report: `Docs/researches/groups/group-002257-da1928088e36_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/mars.c`
- Purpose: gspca driver for Mars-Semi MR97311A JPEG webcams, including bridge init, MI sensor writes, JPEG header synthesis, and simple image/illuminator controls.
- Important symbols/config: `struct sd` stores cached JPEG header and control handles; `reg_w()` sends bulk writes; `mi_w()` programs the sensor; two JPEG modes are exposed (`320x240`, `640x480`); `mi_data` is the hardcoded sensor init table.
- Dependencies/integration: depends on gspca, `jpeg.h`, USB bulk transfers, and V4L2 control clustering. `sd_start()` creates the JPEG header, initializes bridge/sensor state, enables isochronous transfer, then applies current controls.
- Risks: packet framing is signature-based and can mis-sync if payload accidentally matches the marker pattern; the driver has almost no readback or validation; illuminator exclusivity is enforced by mutating sibling control state in `mars_s_ctrl()`.
- Study notes: `sd_pkt_scan()` prepends a synthetic JPEG header per frame, so the on-wire stream is not directly standard JPEG.
