# Research: sources/bpf-next/drivers/media/common/b2c2/flexcop.c

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/b2c2/flexcop.c`
- Purpose: main FlexCop core module: module params, DVB demux plumbing, reset/bring-up, and shared allocation/exported helpers.
- Important symbols: `flexcop_device_initialize()` is the core init sequence; `flexcop_dvb_init()` wires DVB adapter/demux/net/frontend objects; `flexcop_reset()` and `flexcop_reset_block_300()` perform hardware block resets; `flexcop_pass_dmx_*()` feed packets into software demux.
- Dependencies: Linux DVB core, module parameter APIs, FlexCop helpers from sibling files, and device callbacks like `get_mac_addr`, `stream_control`, `read_ibi_reg`, `write_ibi_reg`.
- Integration role: orchestrates full chip setup order: hard reset, revision detect, SRAM/filter init, DVB adapter, I2C, MAC address load, frontend init. It also installs feed callbacks that ultimately drive hardware PID control.
- Risks: init ordering matters, especially I2C before EEPROM/MAC read; `flexcop_sram_init()` return value is ignored here, unlike later init stages; reset uses magic constants (`0xb2`, `0xc259`) taken from hardware spec; `ibi_zero` is global mutable state initialized here.
- Study notes: this file is the best entry point for understanding subsystem ownership and call flow; bus-specific portions are abstracted through `struct flexcop_device`.
