# Research: sources/bpf-next/drivers/hid/hid-mcp2200.c

Source group: `group-001863-a91825a87fa8`
Grouped report: `Docs/researches/groups/group-001863-a91825a87fa8_research.md`

## `sources/bpf-next/drivers/hid/hid-mcp2200.c`
- Purpose: HID transport driver for the Microchip MCP2200 USB-to-GPIO bridge, exposing its 8 pins as a `gpio_chip`.
- Important symbols: raw command IDs (`SET_CLEAR_OUTPUTS`, `CONFIGURE`, `READ_ALL`), packed report structs, `struct mcp2200` state cache, and `template_chip` wiring Linux GPIO callbacks to HID commands.
- Dependencies: Linux HID core, GPIO subsystem, `completion` for request/response synchronization, and `hid-ids.h` for VID/PID matching.
- Integration role: `mcp2200_probe()` starts HID I/O, registers the GPIO chip, and `mcp2200_raw_event()` converts interrupt input reports into cached device state plus completion wakeups.
- Behavior notes: direction changes use `CONFIGURE`, which resets the chip, so `mcp_set_direction()` replays output state afterward; `READ_ALL` is the only synchronized read path and refreshes cached baud/default/alt-pin fields.
- Risks: `mcp_get()` ignores errors from `mcp_get_multiple()` and converts failures to a boolean result; `mcp_set_direction()` ignores the return value of the final state rewrite; protocol handling assumes every command/response is exactly 16 bytes and serialized through one shared `hid_report` buffer.
- Study notes: the driver is mostly a thin HID-to-GPIO adapter; the key control flow is `gpio_chip op -> HID output report -> raw_event completion -> cached state`.
