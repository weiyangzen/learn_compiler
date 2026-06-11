# Research: sources/bpf-next/drivers/misc/cardreader/rtsx_usb.c

Source group: `group-002302-83ac020a1d3f`
Grouped report: `Docs/researches/groups/group-002302-83ac020a1d3f_research.md`

## `sources/bpf-next/drivers/misc/cardreader/rtsx_usb.c`
- Purpose: Realtek USB card-reader core. Implements USB transport, command protocol, clock switching, chip reset/init, autosuspend policy, and MFD child registration for SD/MS functions.
- Important symbols/config:
  - Module param `polling_pipe` selects card-status polling via control pipe or bulk path.
  - Transport helpers: `rtsx_usb_transfer_data`, `rtsx_usb_send_cmd`, `rtsx_usb_get_rsp`, register read/write helpers, PPBUF accessors.
  - `rtsx_usb_switch_clock()` is the USB analogue of PCR clock programming.
  - `rtsx_usb_reset_chip()` programs baseline card-reader registers and OCP/non-crystal mode behavior.
  - `rtsx_usb_probe()` allocates buffers, initializes chip, sets up SG timeout timer, and registers MFD children.
- Dependencies/integration:
  - Uses `linux/rtsx_usb.h` protocol definitions and exposes symbols to child drivers.
  - Integrates with USB PM/autosuspend and child-device wake/resume.
- Risks:
  - Several control/bulk transactions allocate tiny temporary buffers with per-call heap usage.
  - Timeout/cancel behavior for USB SG is custom; races depend on timer vs completion ordering.
  - Autosuspend policy checks live card presence and ongoing operations, so power bugs are possible under contention.
- Study notes: The command protocol is simpler than PCR but still layered: command buffer construction, send, optional response fetch.
