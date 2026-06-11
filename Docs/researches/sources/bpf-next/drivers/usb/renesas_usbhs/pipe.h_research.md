# Research: sources/bpf-next/drivers/usb/renesas_usbhs/pipe.h

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/pipe.h`
- Purpose: pipe-layer structs, flags, iteration macros, and public API.
- Important symbols/config: `struct usbhs_pipe`, `struct usbhs_pipe_info`, flag bits for used/direction/running state, iteration helpers over configured pipes, and pipe/DCP function declarations.
- Dependencies/integration: consumed by FIFO, host, gadget, and common layers; acts as the state carrier linking transfer logic to hardware pipe instances.
- Risks/study notes: `usbhs_pipe_number()` and DCP-as-index-0 are structural assumptions used throughout the driver.
