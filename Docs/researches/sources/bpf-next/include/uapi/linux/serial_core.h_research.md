# Research: sources/bpf-next/include/uapi/linux/serial_core.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/serial_core.h`
- Purpose: extends userspace-visible UART type IDs beyond the historical set in `serial.h`.
- Important symbols/config: additional `PORT_*` identifiers for many SoC and vendor UART implementations plus `PORT_GENERIC = -1`.
- Dependencies/integration: directly includes `serial.h`; these numeric IDs are consumed by serial tools inspecting `serial_struct.type`.
- Risks: comments state values 0-19 are frozen for BusyBox `setserial` compatibility; renumbering is ABI-breaking.
- Study notes: mostly an ID catalog, not behavior-defining code.
