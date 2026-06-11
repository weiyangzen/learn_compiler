# Research: sources/bpf-next/drivers/media/usb/gspca/benq.c

Source group: `group-002255-e4c96053ecee`
Grouped report: `Docs/researches/groups/group-002255-e4c96053ecee_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/benq.c`
- Purpose: GSPCA subdriver for the Benq DC E300 USB camera, using custom paired isochronous endpoints rather than the default GSPCA URB setup.
- Important symbols: one-mode `vga_mode` table exposes 320x240 JPEG; `reg_w()` sends vendor control writes; `sd_isoc_irq()` reconstructs JPEG frames from coordinated URBs on endpoints `0x83` and `0x82`.
- Integration role: `sd_config()` advertises `cam.no_urb_create = 1`, so `sd_start()` manually allocates four ISO URBs and their coherent buffers. `sd_stopN()` halts capture and switches the interface to the highest altsetting.
- Packet handling: packets from endpoint `0x83` carry framing metadata (`0x80/0x04` with `0xba/0xbb`), while the paired `0x82` URB carries continuation data; `gspca_frame_add()` assembles the final JPEG stream.
- Dependencies: entirely built on GSPCA framework services plus raw USB control/isoc APIs.
- Risks/study notes: no explicit JPEG end-marker validation, and URB pairing assumes both endpoints remain synchronized by packet index. Allocation failures in `sd_start()` do not free earlier URBs in this visible code path.
