# Research: sources/bpf-next/include/linux/can/dev/peak_canfd.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/can/dev/peak_canfd.h`
Purpose: wire-format definitions for PEAK’s uCAN firmware protocol. Important symbols are command/message opcodes, many packed command/status/message structs, bitfield packing helpers for timing/filter/options, and accessors like `pucan_cmd_get_opcode()` or `pucan_status_is_busoff()`. Dependencies are endian helpers and CAN conventions; integration role is binary ABI documentation between kernel driver and adapter firmware. Risk/study note: everything is packed and little-endian, so any field-width or alignment mistake breaks protocol compatibility.
