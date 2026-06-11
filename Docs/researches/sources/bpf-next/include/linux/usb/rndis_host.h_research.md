# Research: sources/bpf-next/include/linux/usb/rndis_host.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/rndis_host.h`
- Purpose: host-side RNDIS protocol definitions and helper prototypes for USB networking drivers.
- Important symbols: packed RNDIS message structs (`rndis_init`, `rndis_query`, `rndis_set`, data header, keepalive, etc.), control buffer/timeout constants, default packet filter, driver-info flags, and helpers like `rndis_command()` and `generic_rndis_bind()`.
- Dependencies/integration: used by `usbnet`-style host drivers speaking Microsoft RNDIS over CDC encapsulated control transfers and bulk data.
- Risks/study notes: the wire structs are explicitly packed and offset-based; comments note implementation quirks and mismatch between spec timeout and practical behavior.
