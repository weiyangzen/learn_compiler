# Research: sources/bpf-next/drivers/usb/serial/visor.h

Source group: `group-003457-fc869dd70d99`
Grouped report: `Docs/researches/groups/group-003457-fc869dd70d99_research.md`

## `sources/bpf-next/drivers/usb/serial/visor.h`
- Purpose: protocol and ID definitions shared by `visor.c` for Handspring/Palm/Sony-family devices.
- Important symbols: vendor/product IDs for all supported handhelds; vendor request codes such as `VISOR_GET_CONNECTION_INFORMATION` and `PALM_GET_EXT_CONNECTION_INFORMATION`; protocol structs `visor_connection_info` and `palm_ext_connection_info`.
- Integration role: provides the ABI description for the control transfers used during `visor_probe()` and close handling.
- Risks: packed protocol interpretation is implicit in the struct layouts; any mismatch with device firmware would break endpoint/port discovery.
- Study notes: read this before `visor.c` if you want the Palm/Visor enumeration logic to be legible.
