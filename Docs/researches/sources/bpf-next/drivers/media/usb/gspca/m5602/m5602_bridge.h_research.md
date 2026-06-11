# Research: sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_bridge.h

Source group: `group-002256-93593ba3bfa8`
Grouped report: `Docs/researches/groups/group-002256-93593ba3bfa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_bridge.h`
- Purpose: Shared bridge-register map and per-device state for the ALi m5602 driver family.
- Important symbols: A large set of bridge register defines (`M5602_XB_*`, `M5602_OB_*`), endpoint addresses, timeout constants, and `struct sd` carrying sensor pointer, frame tracking, rotation thread, and multiple V4L2 control clusters (AWB, exposure, gain, flip).
- Dependencies/integration: Includes `gspca.h` and forward-declares bridge/sensor I/O helpers `m5602_read_bridge`, `m5602_write_bridge`, `m5602_write_sensor`, `m5602_read_sensor`; intended for bridge core plus sensor backends.
- Risks: The visible header references `struct m5602_sensor` but that type definition is not in this prompt; many register names are raw numeric aliases with limited semantic grouping beyond comments.
- Study notes: Compared with GL860, this header suggests a more formalized sensor abstraction and explicit control clustering in the per-device state.
