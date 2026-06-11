# Research: sources/bpf-next/drivers/media/usb/as102/as10x_cmd.c

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/as102/as10x_cmd.c`
- Purpose: command-construction and response-parsing layer for common AS10x control operations.
- Important symbols: command helpers `as10x_cmd_turn_on/off`, `set_tune`, `get_tune_status`, `get_tps`, `get_demod_stats`, `get_impulse_resp`; framing helpers `as10x_cmd_build()` and `as10x_rsp_parse()`.
- Dependencies/integration: all helpers operate on `struct as10x_bus_adapter_t` command/response buffers and call the bus `xfer_cmd` op supplied by the USB layer.
- Risks: all commands mutate a shared `cmd_xid`; correct external locking around adapter access matters. Wire-format conversion is manual and uses explicit endian conversions throughout; missing one would create silent protocol corruption.
- Study notes: this file is the main source for request/response lengths and procedure IDs used over the control transport.
